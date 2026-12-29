Hands-on homelab covering file-based IOC validation, VirusTotal threat intelligence enrichment, and Advanced Hunting in Microsoft Defender for Endpoint (MDE). Used PowerShell (`Get-FileHash`) to hash a suspiciously named archive and identified it as an empty (0-byte) file (`0` detections) to avoid a filename-based false IOC. Reviewed a separate malicious `.msi` sample in VirusTotal across metadata, sandbox behavior, and MITRE ATT&CK mappings, verified Microsoft Defender Antivirus quarantined it on an isolated VM, and ran a `DeviceFileEvents` KQL hunt that surfaced a benign browser asset for hash extraction and validation.

## Production Triage Notes
- **Check VirusTotal directly:** Alerts usually show only a headline ratio. A hash-only lookup (avoid uploading unknown internal files publicly) verifies scan freshness, vendor labels, **Details**, **Relations**, **Behavior**, and **Community** notes—especially when a score is low, `0`, or outdated.
- **`0` detections does not mean safe:** New payloads, modified files, and abused legitimate tools (LOLBins) often return `0` detections. Also review `DeviceNetworkEvents`, `DeviceProcessEvents`, `DeviceFileEvents`, `DeviceRegistryEvents`, `DeviceEvents`, and `DeviceLogonEvents` as relevant, confirm sensor health before treating empty results as clean, and keep uncertain cases open for review.
- **Containment vs. IOC blocking:** Adding a file-hash indicator (**Block and remediate**, with **Generate alert** enabled) helps block future reads, writes, or executions across the fleet, but generally does not immediately remove dormant copies on disk until accessed or scanned. Clean up impacted devices separately via **Stop and quarantine file**, an AV scan, or Live Response, then verify in Action Center and `DeviceFileEvents` / `DeviceEvents`.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 4 Walkthrough with Screenshots (PDF)](lab-04-mde-ioc-virustotal-hunting.pdf)
