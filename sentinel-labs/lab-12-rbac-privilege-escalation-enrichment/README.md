# Lab 12: Automated Multi-Source Incident Enrichment for Azure RBAC Privilege Escalation

## Overview
Hands-on homelab covering automated multi-source incident enrichment for Azure RBAC role-assignment alerts in Microsoft Sentinel using an Azure Logic App playbook—extracting Account and IP entities, querying Microsoft Entra ID account details and VirusTotal IP reputation into `UserContext` and `IPContext` variables, posting a consolidated enrichment brief to incident comments, and applying the `RBAC-Enriched` tag.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 12 Walkthrough with Screenshots (PDF)](lab-12-rbac-privilege-escalation-enrichment.pdf)
