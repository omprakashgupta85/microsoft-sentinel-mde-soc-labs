# Lab 6: MDE Incident Response — Device Isolation, Live Response, Remediation & Recovery

## Overview
Hands-on homelab covering the end-to-end Incident Response (IR) workflow in Microsoft Defender for Endpoint (MDE) on Windows test device `VM44`. Initiated containment via MDE Device Isolation (with selective isolation enabled for Outlook, Teams, and Skype for Business during the lab test; full network isolation leaves that option unchecked; logged in Action Center History), submitted forensic evidence collection (`Collect investigation package`), established a remote Live Response session (`connect`, `services`) to inspect the endpoint while isolated, launched a Defender Antivirus `Full Scan` (`AV Scan initiated for remediation`), documented real-world Mimikatz credential-hygiene actions (password reset and Entra ID session revocation), and restored connectivity via `Release from isolation` (`Release from isolation completed`). Also outlines post-recovery validation where MDE lowering the machine risk score (`Low`/`None`) allows Intune to mark `VM44` as `Compliant` again and Entra Conditional Access (tested in Lab 3) to restore access.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 6 Walkthrough with Screenshots (PDF)](lab-06-mde-incident-response-live-response.pdf)
- 
