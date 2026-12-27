# Lab 5: Intune Attack Surface Reduction (ASR) Rules — Audit to Block

## Overview
Hands-on homelab covering phased Attack Surface Reduction (ASR) deployment and validation via Microsoft Intune on Windows test device `VM44`. Configured six key ASR rules (Office child processes, Office executable content, Office code injection, Office communication child processes, LSASS credential stealing, and executable content from email/webmail) starting in `Audit` mode, verified local policy delivery with PowerShell (`Get-MpPreference`, action code `2` for Audit and `1` for Block), and tested using Microsoft's benign ASR demo package (`ASRSamplesAll.zip` / `TestFile OfficeChildProcess D4F940AB-401B-4EFC-AADC-AD5F3C50688A.docm`). Verified Audit-mode logging in Windows Event Viewer (`Event ID 1122` captured on `9E6C4E1F-7D60-472F-BA1A-A39EF669E4B2`, with `Event ID 1121` documented as the expected Block-mode event), then promoted `Block all Office applications from creating child processes` (`D4F940AB-401B-4EFC-AADC-AD5F3C50688A`) to `Block` mode while keeping the remaining five rules in `Audit` mode. Also includes a Defender XDR Advanced Hunting `DeviceEvents` reference KQL query (`ActionType startswith "Asr"`) for SOC-scale monitoring across endpoints.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 5 Walkthrough with Screenshots (PDF)](lab-05-intune-asr-audit-to-block.pdf)
