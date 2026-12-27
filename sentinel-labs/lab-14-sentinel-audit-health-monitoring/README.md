# Lab 14: Microsoft Sentinel Audit and Health Monitoring

## Overview
Hands-on homelab covering operational health and configuration auditing in Microsoft Sentinel using `_SentinelAudit()` to track analytics rule changes and `_SentinelHealth()` to monitor component status (noting singular vs. plural resource-type naming conventions). Built and validated a watchdog rule to detect analytics rule deletions and trigger incidents in the Microsoft Defender portal, alongside cost and noise-tuning notes covering free `SentinelHealth` vs. billable `SentinelAudit` ingestion and filtering authorized changes with Watchlists.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 14 Walkthrough with Screenshots (PDF)](lab-14-sentinel-audit-health-monitoring.pdf)
  
