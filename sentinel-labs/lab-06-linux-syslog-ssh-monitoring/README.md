# Lab 6: Linux Syslog & Failed SSH Login Monitoring with Microsoft Sentinel

## Overview
Foundational homelab covering Linux SSH authentication monitoring in Microsoft Sentinel by collecting `LOG_AUTH` and `LOG_AUTHPRIV` events at the `LOG_INFO` level, scoping `Syslog` queries to `sshd`, and monitoring for repeated failed SSH logins as well as subsequent successful logins (`Accepted password` / `Accepted publickey`).

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full Lab 6 Walkthrough with Screenshots (PDF)](lab-06-linux-syslog-ssh-monitoring.pdf)
