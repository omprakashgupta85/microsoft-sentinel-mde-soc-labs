# Lab 13: Automated Threat Enrichment in Microsoft Sentinel Using VirusTotal (SOAR)

## Overview
Hands-on homelab covering automated file-hash threat enrichment in Microsoft Sentinel using an Azure Logic App playbook (`Playbook-VIrusTotalIntegration`) triggered by an automation rule with `FileHash` entity mapping—querying VirusTotal, branching on 3 or more malicious detections, and automatically updating incident comments, severity, and `VT-Malicious` or `VT-Clean` tags, alongside Logic App managed identity permissions.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 13 Walkthrough with Screenshots (PDF)](lab-13-virustotal-threat-enrichment-soar.pdf)
