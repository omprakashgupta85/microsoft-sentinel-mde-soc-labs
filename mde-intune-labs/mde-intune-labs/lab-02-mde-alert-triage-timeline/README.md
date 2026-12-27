# Lab 2: MDE Alert Detection, Evidence Triage & Device Timeline Investigation

## Overview
Hands-on homelab covering end-to-end alert triage and investigation in Microsoft Defender for Endpoint (MDE) on Windows 11 test device `VM200` (`VM200\azureuser`). Triggered a controlled Defender simulation (`[Test Alert] Suspicious Powershell commandline`, MITRE ATT&CK `T1059.001`) attempting a hidden loopback download (`http://127.0.0.1/1.exe` → `C:\test-WDATP-test\invoice.exe`), confirmed Living-off-the-Land (LotL) abuse of clean signed `powershell.exe` (PID `9184`, VirusTotal `0/70`), traced the parent-child Process Tree from `winlogon.exe` through `cmd.exe` (PID `11460`) to `powershell.exe`, correlated raw events in the Device Timeline (`4:32:04`–`4:32:10 PM`), noted that `invoice.exe` never executed as a child process, and closed the alert as `Informational, expected activity` (`Security testing`).

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 2 Walkthrough with Screenshots (PDF)](lab-02-mde-alert-triage-timeline.pdf)
