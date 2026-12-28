# Lab 2: MDE Alert Detection, Evidence Triage & Device Timeline Investigation

## Overview
Hands-on homelab covering end-to-end alert triage and investigation in Microsoft Defender for Endpoint (MDE) on Windows 11 test device `VM200` (`VM200\azureuser`). Triggered a controlled Defender simulation (`[Test Alert] Suspicious Powershell commandline`, MITRE ATT&CK `T1059.001`) attempting a hidden loopback download (`http://127.0.0.1/1.exe` → `C:\test-WDATP-test\invoice.exe`), confirmed Living-off-the-Land (LotL) abuse of clean signed `powershell.exe` (PID `9184`, VirusTotal `0/70`), traced the parent-child Process Tree from `winlogon.exe` through `cmd.exe` (PID `11460`) to `powershell.exe`, correlated raw events in the Device Timeline (`4:32:04`–`4:32:10 PM`), noted that `invoice.exe` never executed as a child process, and closed the alert as `Informational, expected activity` (`Security testing`).

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 2 Walkthrough with Screenshots (PDF)](lab-02-mde-alert-triage-timeline.pdf)

## Production Note: Beyond Single-Device Triage
While this lab validated a simulated alert on `VM200` through the Process Tree and Device Timeline, in production I would not rely solely on a clean binary reputation (`VirusTotal 0/70` for signed `powershell.exe`) or a single endpoint's alert view. Before closing a suspicious PowerShell download alert, I would pivot into Advanced Hunting across the fleet:

- **Execution & blast radius (`DeviceProcessEvents`):** Confirm whether the target payload (`invoice.exe`) spawned and check for similar PowerShell download commands on other devices.
- **Disk artifacts (`DeviceFileEvents`):** Verify whether the file was actually written, renamed, or deleted, and capture its `SHA256` for reputation lookups or IOC blocking.
- **Outbound callback (`DeviceNetworkEvents`):** Check whether `powershell.exe` connected to an external IP/URL (loopback `127.0.0.1` in this test) and hunt for other hosts contacting the same destination.
- **Additional checks:** Review script content for obfuscation (via `DeviceEvents` or Windows PowerShell Script Block Logging Event ID `4104`), check persistence mechanisms if a payload ran (e.g., `DeviceRegistryEvents` or scheduled tasks), and confirm written authorization with the user before closing as expected activity.

**Check PowerShell execution & payload spawn (`DeviceProcessEvents`):**
```kql
DeviceProcessEvents
| where Timestamp > ago(7d)
// Remove the DeviceName filter below to check fleet-wide blast radius
| where DeviceName =~ "vm200"
| where (FileName =~ "powershell.exe" and ProcessCommandLine has_any ("DownloadFile", "invoice.exe", "IEX", "-enc"))
    or FileName =~ "invoice.exe"
| project Timestamp, DeviceName, AccountName, InitiatingProcessFileName, FileName, ProcessCommandLine
| order by Timestamp desc
```

**Check if the payload touched disk (`DeviceFileEvents`):**
```kql
DeviceFileEvents
| where Timestamp > ago(7d)
| where FolderPath contains "test-WDATP-test" or FileName =~ "invoice.exe"
| project Timestamp, DeviceName, ActionType, FileName, FolderPath, InitiatingProcessFileName, SHA256
| order by Timestamp desc
```

**Check outbound network activity from PowerShell (`DeviceNetworkEvents`):**
```kql
DeviceNetworkEvents
| where Timestamp > ago(7d)
| where DeviceName =~ "vm200"
| where InitiatingProcessFileName =~ "powershell.exe"
| project Timestamp, DeviceName, InitiatingProcessFileName, ActionType, RemoteIP, RemoteUrl, RemotePort
| order by Timestamp desc
```
