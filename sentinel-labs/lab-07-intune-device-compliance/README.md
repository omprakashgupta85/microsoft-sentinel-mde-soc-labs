# Lab 7: Intune Device Compliance Monitoring with Microsoft Sentinel

## Overview
Foundational homelab covering exporting Intune `DeviceComplianceOrg` diagnostic logs into the `IntuneDeviceComplianceOrg` table in Microsoft Sentinel, deduplicating device records with `summarize arg_max(TimeGenerated, *)`, and filtering non-compliant device states using the `=~` operator.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 7 Walkthrough with Screenshots (PDF)](lab-07-intune-device-compliance.pdf)
