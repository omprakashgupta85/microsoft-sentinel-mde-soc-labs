# Lab 13: Automated Threat Enrichment in Microsoft Sentinel Using VirusTotal (SOAR)

## Overview
Hands-on homelab covering automated file-hash threat enrichment in Microsoft Sentinel using an Azure Logic App playbook (`VIrusTotalIntegration`, Consumption plan, System-Assigned Managed Identity) with two-layer RBAC (`Microsoft Sentinel Responder` and `Microsoft Sentinel Automation Contributor`). Extracts mapped `FileHash` entities via `Entities - Get FileHashes`, loops through indicators with VirusTotal API v3 (`Get file report`), and branches on `malicious >= 3`—escalating malicious hits (`VT-Malicious`, `High` severity, `Active`/`Open`, owner assigned) while conservatively tagging clean hits (`VT-Clean`) without auto-closing—validated across manual (Case ID `9`), EICAR malicious (Case ID `15`), and clean empty-file (Case ID `55`) test runs.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 13 Walkthrough with Screenshots (PDF)](lab-13-virustotal-threat-enrichment-soar.pdf)
