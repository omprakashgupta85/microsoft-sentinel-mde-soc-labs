# Lab 1: Intune Enrollment, MDE Onboarding & Endpoint Security Baseline

## Overview
Hands-on homelab covering registering and enrolling Windows test device `VM44` into Microsoft Intune, enabling the Intune–Microsoft Defender for Endpoint (MDE) cloud connector, deploying the `LAB-MDE-EDR-Onboarding` EDR policy (`Auto from connector`), verifying onboarding in Microsoft Defender XDR and confirming the local `Sense` service via PowerShell (`Get-Service Sense`) and `services.msc`, applying the Defender Antivirus baseline (`LAB-MDE-DefenderAV-Windows`), reviewing Attack Surface Reduction (ASR) rules across `Audit` and `Block` modes, and reviewing Defender RBAC roles.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 1 Walkthrough with Screenshots (PDF)](lab-01-intune-enrollment-mde-onboarding.pdf)

## Production Note: Fleet-Wide Sensor Health Monitoring
While this lab verified onboarding on a single test device, in production I would monitor fleet-wide onboarding and sensor health using the `DeviceInfo` table in Microsoft Defender XDR Advanced Hunting (`OnboardingStatus` and `SensorHealthState`) alongside the Defender portal's Device health report, then check `DeviceProcessEvents` to confirm live telemetry is actively flowing from onboarded endpoints.

**Check onboarding status & sensor health (`DeviceInfo`):**
```kql
DeviceInfo
| summarize arg_max(Timestamp, *) by DeviceId
| where SensorHealthState != "Active"
| project Timestamp, DeviceName, OSPlatform, OSBuild, OnboardingStatus, SensorHealthState
