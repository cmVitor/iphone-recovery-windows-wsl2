# Troubleshooting by failure stage

Preserve logs privately and correlate timestamps across the three terminals. Each symptom below occurred at a different stage of the reported recovery.

## Restore Mode never appears

```text
Waiting for device to enter restore mode...
Device failed to enter restore mode.
Device reconnected in Recovery mode, most likely image personalization failed.
```

In this case, iBEC, RestoreRamDisk and RestoreKernelCache had transferred. The phone disappeared during the USB handoff to Restore Mode, and the Windows log contained `CR_REMOVE_VETOED` and `PNP_VetoOutstandingOpen`. The idevicerestore message is a diagnostic hint. Check USB evidence as well as any earlier signing or personalization error.

1. In Windows, run `usbipd list` while the auto-attach terminal stays open. Confirm the correct BUSID and whether the new device is shared or attached as the identity changes from `05ac:1281` to `05ac:12ac`. A disconnect is expected; verify that Restore Mode appears and attaches.
2. In Ubuntu, use `sudo dmesg -w` to watch disconnect and re-enumeration and `lsusb` to check whether the Restore Mode device reaches WSL.
3. In Windows Event Viewer, open **Windows Logs → Application** and examine usbipd events at the matching timestamps. The upstream troubleshooting page describes service logging to the Application log. [usbipd-win troubleshooting](https://github.com/dorssel/usbipd-win/wiki/Troubleshooting)
4. Once any other update, sync or backup has ended, quit Apple Devices and any other app using this phone. If the veto persists, use the event details and Task Manager to identify the process, and inspect candidate services with PowerShell. Names vary by installation. An Apple-related name alone is insufficient to establish ownership.

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.Name -match 'Apple|iTunes|Bonjour' -or $_.DisplayName -match 'Apple|iTunes|Bonjour' } |
  Select-Object Name, DisplayName, State, StartMode, ProcessId, PathName
```

If evidence identifies a specific competing service and it is safe to stop it, record its name and prior state. In an administrator PowerShell, stop just that service and check its state. Keep the session or record the name for cleanup. After handing USB back, start it again if it was previously running. The case confirmed interference from Apple software, but did not record a definitive list of service names.

```powershell
$AppleService = Read-Host 'Exact service name confirmed during diagnosis'
Stop-Service -Name $AppleService
Get-Service -Name $AppleService
```

```powershell
Start-Service -Name $AppleService
```

## NORData stalls

The device successfully reached Restore Mode, then the transfer stopped at:

```text
Sending NORData now...
device_control_input: ERROR (on device): asyncReadComplete, message was too large (65536 bytes, max = 65535)
```

The Ubuntu-packaged daemon was `1.1.1-2ubuntu0.1`. According to PR #292, a separate zero-length packet (ZLP) terminating a bulk transfer whose length is an exact multiple of the endpoint packet size can appear to complete in Linux while being dropped before reaching the device. The device may then read into the next message. When client data would land on that boundary, the PR sends its last byte in a second TCP segment, preserving the byte stream and avoiding the ZLP for that transfer. Other packet types retain their existing handling. [hamagharbi's explanation](https://github.com/libimobiledevice/usbmuxd/pull/292) · [usbipd-win issue #924](https://github.com/dorssel/usbipd-win/issues/924)

### Hand the socket over to the patched daemon

Do this before an Update or after a failed attempt has ended. Never disconnect the phone or kill a process while the installation is progressing.

```bash
pgrep -a -x usbmuxd
sudo ss -xlpn | grep '/usbmuxd'
ps -p 1 -o comm=
```

When PID 1 is systemd, inspect `systemctl list-units --all 'usbmuxd*'`. If `usbmuxd.service` is active and owns the listener, record its prior state and run `sudo systemctl stop usbmuxd.service`. If a socket or device event starts it again, identify and suspend only the responsible activation for this session before retrying, then restore that activation afterwards. Without systemd, identify the existing daemon's executable and supervisor before requesting a graceful stop. Use `sudo kill -TERM PID` only with the confirmed daemon PID in place of `PID` and when no update is running. Verify that no competing listener remains before starting the corrected binary. A socket pathname by itself does not prove a daemon is listening.

Run the patched binary from [Terminal 2](setup.md#terminal-2--ubuntu-corrected-usbmuxd), then use:

```bash
test -S /var/run/usbmuxd && sudo ss -xlpn | grep '/usbmuxd'
pgrep -a -x usbmuxd
```

If in doubt, compare `sudo readlink /proc/PID/exe` for the listener PID with the build path. After the recovery, stop the foreground daemon and restart the system service if it was previously active.

In the reported third attempt, the NORData line stayed unchanged for about 20 minutes and usbmuxd emitted the oversized-message error. Some processes did not respond to Ctrl+C or SIGTERM and had to be forcibly terminated. That was exceptional. Elapsed time alone cannot establish a hang, and forced termination during a write can make recovery harder.

## Firmware and storage checks

- For ticket or personalization errors, check connectivity to Apple and current signing for the exact build before attributing the failure to USB. The original guide also reports a separate Yonkers ticket issue on newer models with libtatsu 1.0.5. The pins in this repository describe the iPhone 13 case. [3SENN build notes](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage#1-build-the-patched-idevicerestore)
- If the build lacks the expected Update identity or the tool indicates erasure, stop before confirming and recheck the manifest.
- If storage preallocation still fails, compare the logged override with the same-build space check and verify that the patched binary is the one invoked. Recalculate using the size actually declared in the failed run. [Sizing instructions](setup.md#calculate-the-cryptex-override)
