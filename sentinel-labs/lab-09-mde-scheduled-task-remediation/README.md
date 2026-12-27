# Lab 9: Microsoft Defender for Endpoint Detection, Live Response & Sentinel Integration

## Overview
Hands-on homelab simulating scheduled task persistence (`WindowsUpdateAssist`, MITRE ATT&CK `T1053.005`) on `VM100`, detecting `schtasks.exe` activity via `DeviceProcessEvents` KQL, remediating and testing rollback with Defender Live Response (`scheduledtasks`, `remediate`, `undo scheduledtask`), syncing incidents into Microsoft Sentinel via the Defender XDR connector, and closing the test incident as `Informational, expected activity – Security testing`.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 9 Walkthrough with Screenshots (PDF)](lab-09-mde-scheduled-task-remediation.pdf)
  
