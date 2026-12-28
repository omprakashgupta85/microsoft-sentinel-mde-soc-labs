# Lab 7: End-to-End Credential Access Simulation, KQL Hunting & Live Response Remediation

## Overview
Hands-on end-to-end SOC homelab on Windows test device `VM400` (`VM400\azureuser`) covering adversary emulation, alert triage, KQL threat hunting, containment, and active Live Response remediation in Microsoft Defender for Endpoint (MDE). Installed and verified `Invoke-AtomicRedTeam`, then ran `rundll32.exe keymgr,KRShowKeyMgr` directly in PowerShell (rather than via `Invoke-AtomicTest -TestNumbers`) to simulate credential-store access (`MITRE ATT&CK T1555`). Triaged the resulting High-severity incident (`Credentials accessed from password stores`, Case ID `3`) and mapped the parent-child process lineage (`explorer.exe` PID `7928` → `powershell.exe` PID `4504` → `rundll32.exe` PID `12864`), highlighting living-off-the-land behavior (`VirusTotal 0/71` on the signed binary alongside a `Suspicious` Defender verdict). Validated raw telemetry with a `DeviceProcessEvents` KQL query, submitted containment actions (`Collect investigation package`, `Start antivirus scan`, and `Isolate device`), established a Live Response session to inspect `rundll32.exe` (PID `12864`), terminated and quarantined the live process with `remediate process 12864` (`"remediation_status": "Quarantined"`, `"remediation_state": "Finished"`, `"error_hresult": 0`), verified removal (`Specified process was not found in system`), and documented release from isolation and case closure (with separate screenshots for final Action Center completion states and Step 6 closure not captured separately).

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 7 Walkthrough with Screenshots (PDF)](lab-07-credential-access-kql-live-response.pdf)
- 
