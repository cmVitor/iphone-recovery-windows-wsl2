# iPhone Full Storage Recovery — Windows & WSL2

**Recovering an iPhone stuck in Recovery Mode after a full-storage update failure, without a Mac or factory reset.**

![Windows](https://img.shields.io/badge/Windows-46627A)
![WSL2](https://img.shields.io/badge/WSL2-46627A)
![Successful Recovery](https://img.shields.io/badge/Successful%20Recovery-356B50)
![iPhone 13](https://img.shields.io/badge/iPhone%2013-555555)
[![CC BY 4.0](https://img.shields.io/badge/CC%20BY%204.0-555555)](LICENSE)

[Leia em português brasileiro](README.pt-BR.md)

An iPhone 13 (128 GB) with less than 200 MB free entered a Recovery Mode loop after Apple Devices failed to finish an update. The log showed a Cryptex1 preallocation error. The phone booted normally after the Update on December 5, 2026.

| Metric | Before | After |
| --- | --- | --- |
| iOS | 18.6.2 (before the failed update) | 27.2.1 (24B156) |
| System Data | 74 GB | 6 GB |
| Device state | Stuck in Recovery Mode | Booted normally |

**The owner confirmed no data loss.** Photos, WhatsApp conversations, other apps and their data, and saved passwords were all preserved on this iPhone.

System Data fell by approximately **91.9% (68 GB)**. The [recovery report](docs/recovery-report.md) records the outcome and the two USB failures.

## Before starting

- Match the specific `Failed preallocation due to space` error for Cryptex1 in your update log. Recovery Mode alone is insufficient to diagnose this issue.
- This is experimental and can result in data loss. Make and check an encrypted local backup whenever possible. Keep its password and backup files private.
- You need Windows with WSL2, Ubuntu, usbipd-win, a reliable USB data cable, enough disk space in WSL for the IPSW and builds, and network access to Apple's signing service. The case used Ubuntu 22.04 and usbipd-win 5.3.0.
- Use a compatible, currently Apple-signed IPSW and its Update identity. Never use `-e` or `--erase` to preserve data. Keep interactive checks enabled by omitting `--no-input`. Activation Lock and passcode requirements still apply.

## Procedure

The detailed guides are in English. PowerShell commands run on Windows. Bash commands run inside Ubuntu on WSL2.

1. [Build the pinned libraries, patched idevicerestore and patched usbmuxd](docs/build.md) under a private workspace outside this repository.
2. [Check the backup, validate the IPSW and calculate the Cryptex override](docs/setup.md). The value `6357` belongs to this case.
3. Follow the [three-terminal runbook](docs/setup.md#run-the-update). Keep auto-attach in PowerShell and the corrected usbmuxd in Ubuntu running while idevicerestore performs the Update in a second Ubuntu terminal.
4. After the phone boots, check the iOS version, storage and the data you need, then [return USB control to Windows](docs/setup.md#return-usb-control-to-windows).

## Known problems

- [Recovery Mode returns before Restore Mode](docs/troubleshooting.md#restore-mode-never-appears). Check USB handoff and correlate Windows veto messages with Linux disconnects.
- [The update stalls at NORData](docs/troubleshooting.md#nordata-stalls). Check which usbmuxd is serving the socket and look for the oversized-message error.
- [Firmware or Cryptex checks fail](docs/troubleshooting.md#firmware-and-storage-checks). Recheck Apple signing, the Update identity and the numbers from the same IPSW.

## Credits and contributions

- [3SENN](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage) developed the Cryptex workaround, idevicerestore patch and sizing helper.
- [libimobiledevice contributors](https://github.com/libimobiledevice) maintain [idevicerestore](https://github.com/libimobiledevice/idevicerestore), [usbmuxd](https://github.com/libimobiledevice/usbmuxd) and the supporting libraries. [hamagharbi's usbmuxd PR #292](https://github.com/libimobiledevice/usbmuxd/pull/292) addresses the USB transfer issue.
- [Frans van Dorsselaer and usbipd-win contributors](https://github.com/dorssel/usbipd-win) provide USB forwarding to WSL2.

Open an issue with your model identifier, iOS versions and builds, Windows and WSL versions, tool revisions, failure stage, sanitized excerpts and verification actually performed. Open a pull request for documentation corrections and update both READMEs when their shared instructions change. Keep ECID, UDID, serial number, IMEI, nonces, credentials, backups, IPSWs and raw logs private. Link to upstream code and patches in place of uploading them.

## License

The original documentation is licensed under [CC BY 4.0](LICENSE). Third-party tools, patches and scripts retain the licenses of their respective projects.
