# Recovery report — iPhone 13, December 5, 2026

| Item | Observed |
| --- | --- |
| Device | iPhone 13, 128 GB |
| Product / board | `iPhone14,5` / `d17ap` |
| Original iOS | 18.6.2 |
| Installed iOS | 27.2.1 (24B156) |
| Space used before | About 126–127 GB, less than 200 MB free |
| Before the update | System Data 74 GB, photos about 20 GB, WhatsApp over 10 GB, iCloud full |
| After the update | Normal boot, System Data 6 GB, approximately 68 GB lower |
| Host | Windows, WSL2 with Ubuntu 22.04, usbipd-win 5.3.0, libusb 1.0.25 |

The device booted normally after the Update without a factory reset. After recovery, the owner checked the phone and confirmed that all personal data was preserved, including photos, WhatsApp conversations, other apps and their data, and saved passwords. The owner reported no data loss on this device.

## Backup and initial diagnosis

Apple Devices created an encrypted local backup before the recovery. Its metadata showed `SnapshotState: finished`, `IsEncrypted: True`, `Product Type: iPhone14,5` and `Product Version: 18.6.2`. A `Manifest.db` of about 189.48 MB was present. These observations record the apparent backup state. A full restore or file-level validation of the backup is unconfirmed.

Apple Devices failed during update installation or verification and the phone kept returning to Recovery Mode. The log contained these lines:

```text
Failed preallocation of 6178209792 bytes for /mnt9/cryptex1/current/os.dmg
Failed preallocation due to space. No hope in this succeeding, bailing.
```

The manifest reported `Cryptex1,SystemOSSize` of 5892 MiB. The log values were `SpaceNeededForRestore: 6221 MB` and `ContainerFreeSpace: 6536 MB`. The case applied `5892 + (6536 - 6221) + 150 = 6357` using the upstream sizing heuristic. The Apple Devices IPSW was copied into the WSL filesystem.

| Firmware evidence | Observed |
| --- | --- |
| Filename | `iPhone14,5_27.2.1_24B156_Restore.ipsw` |
| SHA-256 | `85521cffa10b9ce21af7b656c1e3d0fe1621257028a6c2d3b0b282bcb78b3b08` |
| Manifest version / build | `27.2.1` / `24B156` |
| Supported product / matching DeviceClass | `iPhone14,5` / `d17ap` |
| Identity used | `Update`, `Customer Upgrade Install (IPSW)` |

The manifest also contained an Erase variant. The original hash is a record of the file used at the time. Apple signing status must be checked again for future runs.

## What changed between attempts

1. The early attempts sent iBEC, RestoreRamDisk and RestoreKernelCache, then failed to reach Restore Mode. usbipd reported `CR_REMOVE_VETOED` and `PNP_VetoOutstandingOpen`. Closing the competing Apple software and keeping auto-attach with AutoBind on the selected port enabled the Recovery-to-Restore transition.
2. Attempt 3 entered Restore Mode but stalled at `Sending NORData now...`. The distro usbmuxd logged an oversized USB message. Some stalled processes required forced termination after Ctrl+C and SIGTERM failed.
3. Attempt 4 ran the PR #292 daemon `1.1.1-73-g4afca63` in the foreground and the patched idevicerestore `1.0.0-276-g60192e9-dirty` with libirecovery 1.3.1 and libtatsu 1.0.5. It used the same IPSW, explicit Update variant, and override of 6357. The [runbook](setup.md#run-the-update) records the command.

The recovery workspace was `~/iphone-recovery`, with `install/`, `firmware/`, `idevicerestore/`, `iphone-stuck-in-recovery-full-storage/` and `usbmuxd-patched/` as siblings. Its contents are private.

## Evidence from the final attempt

```text
Done sending NORData
Unmounting filesystems (29)
Checking filesystems (15)
About to send BuildIdentity Dict...
Declaring Cryptex1,SystemOSSize as 6357 MiB (real size 5892 MiB)
Sending BuildIdentityDict now...
Done sending BuildIdentityDict
```

Later in the same run:

```text
Sealing System Volume (77)
Got status message
Status: Restore Finished
```

The iPhone rebooted, displayed a second progress bar and reached a normal boot. The observed System Data figures are the reported before-and-after readings from this device. The full Windows build, exact Apple service names and 3SENN checkout revision were not supplied.
