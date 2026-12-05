# iPhone full-storage recovery on Windows and WSL2

[Leia em português brasileiro](README.pt-BR.md)

An iPhone 13 with less than 200 MB free entered a Recovery Mode loop after Apple Devices failed to finish an iOS update. The update log pointed to a Cryptex1 disk image that could not be preallocated. On December 5, 2026, the phone booted normally after an Update to iOS 27.2.1 (24B156) using Windows and WSL2, with no Mac or factory reset. Verification of individual photos, WhatsApp conversations and other files has not been confirmed.

**System Data on the same 128 GB iPhone** (each full block represents approximately 4 GB)

```text
Before  ██████████████████▌  74 GB
After   █▌                   6 GB
```

System Data fell by approximately 68 GB. See the [recovery report](docs/recovery-report.md) for the evidence and the two USB failures encountered along the way.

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
