# Build the recovery tools on Ubuntu 22.04

The versions below match the successful case. The commands are a reconstruction from the upstream build configurations and were not rerun on the phone. Ubuntu 22.04's packaged libraries did not meet the selected idevicerestore revision's requirements. If you are setting up WSL for the first time, follow [Microsoft’s WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install) and confirm Ubuntu shows version 2 in `wsl --list --verbose`. Open Ubuntu from the Windows Start menu or run `wsl -d Ubuntu-22.04` from PowerShell if that is your distro name. Run the Bash blocks below inside Ubuntu. The working directory `~/iphone-recovery` is inside the Linux filesystem and separate from this documentation checkout. Use a fresh workspace if it already contains an earlier recovery.

```bash
sudo apt update
sudo apt install build-essential git ca-certificates autoconf automake libtool   pkg-config libssl-dev libreadline-dev libcurl4-openssl-dev libzip-dev   zlib1g-dev libusb-1.0-0-dev usbutils python3

export WORK="$HOME/iphone-recovery"
export PREFIX="$WORK/install"
export PKG_CONFIG_PATH="$PREFIX/lib/pkgconfig:$PREFIX/share/pkgconfig"
export LD_LIBRARY_PATH="$PREFIX/lib"
export PATH="$PREFIX/bin:$PATH"
mkdir -p "$WORK/firmware" "$PREFIX"
cd "$WORK"
```

Build in the following order. Each tag links to its upstream `configure.ac`.

| Order | Project and tag | Local prerequisites |
| --- | --- | --- |
| 1 | [libplist 2.7.0](https://github.com/libimobiledevice/libplist/blob/2.7.0/configure.ac) | None |
| 2 | [libimobiledevice-glue 1.3.3](https://github.com/libimobiledevice/libimobiledevice-glue/blob/1.3.3/configure.ac) | libplist |
| 3 | [libusbmuxd 2.1.0](https://github.com/libimobiledevice/libusbmuxd/blob/2.1.0/configure.ac) | libplist, libimobiledevice-glue |
| 4 | [libtatsu 1.0.5](https://github.com/libimobiledevice/libtatsu/blob/1.0.5/configure.ac) | libplist, plus system libcurl |
| 5 | [libimobiledevice 1.4.0](https://github.com/libimobiledevice/libimobiledevice/blob/1.4.0/configure.ac) | libplist, libimobiledevice-glue, libusbmuxd, libtatsu, plus system OpenSSL |
| 6 | [libirecovery 1.3.1](https://github.com/libimobiledevice/libirecovery/blob/1.3.1/configure.ac) | libimobiledevice-glue, plus system libusb and readline |

Use `--without-cython` for libplist and libimobiledevice because this workflow uses their C libraries and CLI tools. Use `--without-udev` for libirecovery to keep its rules out of the system installation. The runbook uses an explicit privileged invocation for USB access. Run the builds without `sudo`. The package installation above is the only build step that needs it. The exports apply to the current Ubuntu terminal. Repeat the exports when opening a new shell for build checks.

```bash
build_library() (
  project="$1"
  tag="$2"
  shift 2
  cd "$WORK" &&
    git clone --branch "$tag" "https://github.com/libimobiledevice/$project.git" &&
    cd "$project" &&
    ./autogen.sh --prefix="$PREFIX" "$@" &&
    make -j"$(nproc)" &&
    make install
)

build_library libplist 2.7.0 --without-cython &&
  build_library libimobiledevice-glue 1.3.3 &&
  build_library libusbmuxd 2.1.0 &&
  build_library libtatsu 1.0.5 &&
  build_library libimobiledevice 1.4.0 --without-cython &&
  build_library libirecovery 1.3.1 --without-udev
```

Stop on a build failure and inspect the first error before continuing. Check the selected versions and the prefix for each local dependency. System libusb reported 1.0.25 in the case.

```bash
for module in libplist-2.0 libimobiledevice-glue-1.0 libusbmuxd-2.0 \
  libtatsu-1.0 libimobiledevice-1.0 libirecovery-1.0; do
  printf '%s ' "$module"
  pkg-config --modversion "$module"
  pkg-config --variable=prefix "$module"
done
pkg-config --modversion libusb-1.0
```

## Patch and build idevicerestore

Use [idevicerestore at `60192e9`](https://github.com/libimobiledevice/idevicerestore/tree/60192e9) and [3SENN's Cryptex patch](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage/blob/main/patches/0001-restore-Allow-overriding-the-declared-Cryptex1-SystemOSSize.patch). The exact checkout of 3SENN's repository during the case was not recorded. Record the revision fetched for your run and check that its patch applies cleanly. The mail patch identifies its originating changeset as `43728bd2057fa05a9390102ab13a0cc3eb3d17f1`.

```bash
cd "$WORK"
git clone https://github.com/3SENN/iphone-stuck-in-recovery-full-storage.git &&
  git -C iphone-stuck-in-recovery-full-storage rev-parse HEAD &&
  git clone https://github.com/libimobiledevice/idevicerestore.git &&
  cd idevicerestore &&
  git switch --detach 60192e9 &&
  patch_file="../iphone-stuck-in-recovery-full-storage/patches/0001-restore-Allow-overriding-the-declared-Cryptex1-SystemOSSize.patch" &&
  git apply --check "$patch_file" &&
  git apply "$patch_file" &&
  ./autogen.sh --prefix="$PREFIX" &&
  make -j"$(nproc)" &&
  make install
```

The patch modifies `src/restore.c` so the host can declare a larger Cryptex1 size in the BuildIdentity sent to the device. The storage preflight can then trigger cleanup before preallocating the real image. The signed IPSW remains intact.

```bash
"$PREFIX/bin/idevicerestore" --version
strings "$PREFIX/bin/idevicerestore" | grep -E 'IDEVICERESTORE_CRYPTEX_SIZE_MIB|Declaring Cryptex1'
ldd "$PREFIX/bin/idevicerestore"
ldd "$PREFIX/bin/irecovery"
```

The case reported `idevicerestore 1.0.0-276-g60192e9-dirty (libirecovery 1.3.1, libtatsu 1.0.5)`. Check that the locally built libraries resolve inside `$PREFIX/lib` and that no dependencies report `not found`. The system libusb, libcurl, libzip and other system libraries resolve outside the prefix.

## Build the corrected usbmuxd

`libusbmuxd` is a client library. `usbmuxd` is the daemon that needs the separate [hamagharbi PR #292](https://github.com/libimobiledevice/usbmuxd/pull/292) fix. The PR documents its base and device-layer changes. The [base configuration](https://github.com/libimobiledevice/usbmuxd/blob/3ded00c/configure.ac) uses libusb, libplist and libimobiledevice-glue, with libimobiledevice for preflight support. Fetch the PR head and check out the case commit by its full hash. If GitHub cannot serve that revision, stop and consult the PR history before choosing a substitute.

```bash
cd "$WORK"
git clone https://github.com/libimobiledevice/usbmuxd.git usbmuxd-patched &&
  cd usbmuxd-patched &&
  git fetch origin refs/pull/292/head &&
  git switch --detach 4afca633b8460416e39dab3fc0e8ae10123cfec6 &&
  ./autogen.sh --prefix="$PREFIX" &&
  make -j"$(nproc)"
```

Run the compiled executable directly. The system daemon remains installed.

```bash
"$WORK/usbmuxd-patched/src/usbmuxd" --version
ldd "$WORK/usbmuxd-patched/src/usbmuxd"
```

The case reported `usbmuxd 1.1.1-73-g4afca63`. Verify that the custom libraries resolve under the prefix before using the daemon.
