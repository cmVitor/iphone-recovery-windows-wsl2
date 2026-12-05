# Prepare and run the Update

Read the [case report](recovery-report.md) to confirm that the failure matches yours. Complete the [build guide](build.md) before attaching the phone. The commands use a separate workspace at `~/iphone-recovery`. Substitute your own workspace if needed.

## Check the backup

If the phone can still be backed up, enable **Encrypt local backup** in Apple Devices and complete a backup. In **Manage Backups**, confirm the expected device and backup date, and check for the lock icon. Keep the backup and password accessible to you. If you already have a backup, preserve it and check those details before proceeding. A completed snapshot and a readable set of metadata give limited evidence of backup health. Recoverability of particular files requires separate verification. [Apple's encrypted backup guide](https://support.apple.com/en-gb/108353)

## Select and verify the IPSW

Identify the product and board from the device or your existing diagnostic records. Prefer the original Apple Devices download for the failed Update if Apple still signs it. The cache location observed on Windows was:

```text
%LOCALAPPDATA%\Packages\AppleInc.AppleDevices_nzyj5cx40ttqa\LocalCache\Roaming\Apple\AMPDevicesAgent\iPhone Software Updates
```

If you need another IPSW, use a firmware index such as [IPSW Downloads](https://ipsw.me/) to locate a currently signed build for the exact product identifier, then download the original IPSW from the Apple-hosted URL it provides. Use the attempted build or a compatible newer signed build. The original guide reports that a failed update can leave version state that prevents downgrading. Apple's authorization server decides signing at installation time. A matching filename, manifest or local hash cannot establish current signing. [Apple's software authorization process](https://support.apple.com/en-gb/guide/security/secf683e0b36/web) · [Original recovery guide](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage)

Copy the IPSW into `~/iphone-recovery/firmware/` on the WSL filesystem. From Windows Explorer, open `\\wsl.localhost\Ubuntu-22.04\home`, then open your Ubuntu user folder and `iphone-recovery\firmware`. Substitute the distribution name shown by `wsl --list --verbose`. Compare the SHA-256 against a trusted reference if available, or compare the original and copied file hashes to verify the copy. Inspect the manifest offline, replacing the example filename.

```bash
export PREFIX="$HOME/iphone-recovery/install"
export LD_LIBRARY_PATH="$PREFIX/lib"
export IPSW="$HOME/iphone-recovery/firmware/your-firmware.ipsw"
sha256sum "$IPSW"
python3 - "$IPSW" <<'PY'
import plistlib
import sys
import zipfile

with zipfile.ZipFile(sys.argv[1]) as ipsw:
    manifest = plistlib.loads(ipsw.read("BuildManifest.plist"))

for key in ("ProductVersion", "ProductBuildVersion", "SupportedProductTypes"):
    print(key, manifest.get(key))
for identity in manifest.get("BuildIdentities", []):
    info = identity.get("Info", {})
    print(*(info.get(key) for key in (
        "DeviceClass", "RestoreBehavior", "Variant", "Cryptex1,SystemOSSize"
    )), sep=" | ")
PY
```

Confirm the product in `SupportedProductTypes`, then find the matching `DeviceClass` with `RestoreBehavior` equal to `Update` and a Cryptex1 size. Record the exact `Variant`. An `Erase` identity may also appear in the output. Use the Update identity exclusively.

## Calculate the Cryptex override

Use the last complete space check from a failed attempt with the same IPSW and device. The [upstream sizing script](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage/blob/main/tools/suggest_cryptex_size.py) pairs the most recent declared size with the last matching `SpaceNeededForRestore` and `ContainerFreeSpace` pair. It reads the actual sizes from Update identities for context.

```bash
python3 "$HOME/iphone-recovery/iphone-stuck-in-recovery-full-storage/tools/suggest_cryptex_size.py" \
  "$IPSW" --log "$HOME/iphone-recovery/failed-update.log"
```

The parser expects idevicerestore log wording. If a same-build Apple Devices log exposes the equivalent values in another format, calculate the value manually as in the case report:

```text
declared Cryptex size + (ContainerFreeSpace - SpaceNeededForRestore) + 150
5892 + (6536 - 6221) + 150 = 6357
```

Use the size that was actually declared in that run. It normally matches the manifest size for an unmodified update. The formula follows the script's empirical arithmetic using the log's MB labels and an override in MiB. It aims to push the preflight just past the reported free space. It is a heuristic, with no universal override or exact MB-to-MiB conversion implied. Without a log, the script adds 748 MiB for a single device class based on 3SENN's original iPhone 15 Pro case. That fallback was not validated in this case. If there is no matching Update identity or no evidence of this specific preallocation error, reassess applicability before trying the override.

## Run the Update

Install usbipd-win from [upstream releases](https://github.com/dorssel/usbipd-win/releases/tag/v5.3.0) if needed and check the distro is running under WSL 2. Keep the WSL distro running throughout. Use one phone on the selected port and finish any ongoing Apple Devices operation before closing Apple software. See [USB troubleshooting](troubleshooting.md#restore-mode-never-appears) if Windows takes the device back.

### Terminal 1 — PowerShell, USB auto-attach

First check the distribution name and BUSID. The case used `Ubuntu-22.04` and `1-1`. The BUSID is specific to the machine and physical port. The phone showed `05ac:1281` in Recovery Mode and `05ac:12ac` in Restore Mode.

```powershell
wsl --list --verbose
usbipd list
```

In an **administrator** PowerShell, bind the device and add a temporary AutoBind rule. Capture the rule GUID from the listing for cleanup. This rule allows AutoBind for the specified port, so keep other devices off that port while the rule exists. AutoBind can leave persistent bindings for multiple device identities. [usbipd-win policy documentation](https://github.com/dorssel/usbipd-win/wiki/New-design%3A-policies/5a7e4994545da1ee0d6d9cc9a6d182c1812f836f)

```powershell
usbipd bind --busid 1-1
usbipd policy add --effect Allow --operation AutoBind --busid 1-1
usbipd policy list
```

In a regular PowerShell, start auto-attach and leave this terminal open until the update and reboot finish. Use another PowerShell to check `usbipd list` when needed. [WSL support](https://github.com/dorssel/usbipd-win/wiki/WSL-support) · [usbipd-win 5.3.0 command definitions](https://github.com/dorssel/usbipd-win/blob/v5.3.0/Usbipd/Program.cs)

```powershell
usbipd attach --wsl Ubuntu-22.04 --busid 1-1 --auto-attach
```

### Terminal 2 — Ubuntu, corrected usbmuxd

Identify and stop any competing Linux daemon using the [daemon handoff steps](troubleshooting.md#nordata-stalls). Then start the patched daemon in the foreground and leave this terminal open.

```bash
sudo env LD_LIBRARY_PATH="$HOME/iphone-recovery/install/lib" \
  "$HOME/iphone-recovery/usbmuxd-patched/src/usbmuxd" -f -v
```

### Terminal 3 — Ubuntu, idevicerestore

Confirm connectivity and that the patched daemon holds the socket. The filtered query displays model and mode information. Keep any unfiltered output private.

```bash
export PREFIX="$HOME/iphone-recovery/install"
lsusb
sudo env LD_LIBRARY_PATH="$PREFIX/lib" "$PREFIX/bin/irecovery" -q |
  grep -E '^(PRODUCT|MODEL|MODE):'
test -S /var/run/usbmuxd && sudo ss -xlpn | grep '/usbmuxd'
```

The following is the successful case command. Set `IPSW`, the override and the exact Update variant for your own validated firmware. Keep the private log path outside the documentation repository. Review the prompts. Never use `-e` or `--erase` to preserve data, and omit `--no-input` so the tool can prompt you.

```bash
export PREFIX="$HOME/iphone-recovery/install"
export IPSW="$HOME/iphone-recovery/firmware/iPhone14,5_27.2.1_24B156_Restore.ipsw"

cd ~/iphone-recovery/idevicerestore &&
  sudo env \
    LD_LIBRARY_PATH="$PREFIX/lib" \
    IDEVICERESTORE_CRYPTEX_SIZE_MIB=6357 \
    "$PREFIX/bin/idevicerestore" \
    --variant "Customer Upgrade Install (IPSW)" \
    --logfile="$HOME/iphone-recovery/recovery-attempt-04.log" \
    "$IPSW"
```

Keep the cable and all three terminals in place during progress and mode changes. After `Status: Restore Finished`, wait for the phone's post-update progress bar to finish and the phone to boot. Check the iOS version, storage, and the photos, conversations and other data you need. Record what you checked before reporting results.

## Return USB control to Windows

After the operation has ended and the phone has finished booting, stop the foreground usbmuxd and auto-attach with Ctrl+C in their respective terminals. In PowerShell, check the current BUSID and detach if still attached. In an administrator PowerShell, remove only the policy added for this procedure and release any bindings added for it. If a mode-specific device is now absent but still listed as persisted, use its binding GUID and `usbipd unbind --guid` after confirming it belongs to this session.

```powershell
usbipd list
usbipd detach --busid 1-1
```

```powershell
usbipd policy list
$RecoveryRuleGuid = Read-Host 'GUID of the AutoBind rule created for this recovery'
usbipd policy remove --guid $RecoveryRuleGuid
usbipd unbind --busid 1-1
usbipd list
```

Restore any Windows services you stopped and any Ubuntu daemon service or activation units you temporarily changed. Reopen Apple Devices after Windows has control of the phone.
