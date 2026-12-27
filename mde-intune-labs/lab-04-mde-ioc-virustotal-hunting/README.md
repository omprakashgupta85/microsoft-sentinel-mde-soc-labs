# Lab 4: MDE IOC Investigation, VirusTotal Reputation & Advanced Hunting

## Overview
Hands-on homelab covering file-based IOC validation, threat intelligence enrichment, and Advanced Hunting in Microsoft Defender for Endpoint (MDE). Calculated the SHA-256 hash of `mimikatz_trunk.zip` on `VM44` using PowerShell (`Get-FileHash`), identifying it as the standard empty (0-byte) file hash (`E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855`, `0/58` on VirusTotal) to avoid a filename-based false IOC. Analyzed a separate suspicious MalwareBazaar `.msi` sample (`320a2103e7dba828db31a8ec2f42ae301ecf1a666e42ac1dfeb7c3ae81e3d6eb`, ~62.81 MB, `19/60` detections, `trojan.shellcode/shellcoderunner`) across VirusTotal metadata, sandbox behavior, and MITRE ATT&CK mappings (`T1091`, `T1082`, `T1120`), distinguishing raw detection ratios from broader file reputation. Executed a keyword-based `DeviceFileEvents` KQL hunt on `VM400` (`telegram`) surfacing a benign Microsoft Edge app asset (`edge_hub_apps_telegra...`) to extract SHA-1/SHA-256 hashes for validation, confirmed Microsoft Defender Antivirus quarantined the `.msi` sample (`Severe` / `Trojan`) on the isolated lab VM, and documented production hash-blocking and containment steps.

> Note: All screenshots come from an isolated personal lab environment using temporary test accounts and resources not reused elsewhere. Lab resources were deleted after testing.

## Full Walkthrough
- [View Full MDE Lab 4 Walkthrough with Screenshots (PDF)](lab-04-mde-ioc-virustotal-hunting.pdf)
