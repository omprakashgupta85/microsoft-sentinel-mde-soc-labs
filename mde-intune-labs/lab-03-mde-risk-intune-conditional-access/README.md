# Lab 3: MDE Device Risk, Intune Compliance & Entra Conditional Access

## Overview
Hands-on homelab demonstrating Zero Trust access enforcement integrating Microsoft Defender for Endpoint (MDE), Microsoft Intune, and Microsoft Entra Conditional Access on Windows test device `VM44`. Configured the `LAB-Windows-Security-Compliance` policy requiring a `Low` (or lower) MDE machine risk score alongside core OS hygiene controls (`Firewall`, `Antivirus`, `Microsoft Defender Antimalware`, `Real-time protection`, and up-to-date security intelligence; `BitLocker`, `Code Integrity`, and `Secure Boot` evaluated as `NotApplicable` on the lab VM and did not cause noncompliance). Verified `VM44` flipped to `Non-Compliant` on machine risk despite healthy local controls, staged a Windows Microsoft 365 Conditional Access policy (`Require multifactor authentication` + `Require device to be marked as compliant`) in `Report-only` mode to validate `Report-only: Failure` in Entra Sign-in logs (noting browser `Device: Unknown` behavior as a separate troubleshooting factor), then enforced the policy (`On`) to confirm access was blocked after Microsoft Authenticator approval (`Device must comply with your organization's compliance requirements.`). Also documents the cross-stack troubleshooting workflow (`Entra ID Sign-in logs → Intune Device Compliance → MDE alert story → remediation & sync`).

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 3 Walkthrough with Screenshots (PDF)](lab-03-mde-risk-intune-conditional-access.pdf)
