# NTDSUtil Active Directory Dump

## Scenario Explanation
Detect dumping of Active Directory database.

## SPL Query
index=sysmon Image="*ntdsutil.exe" TargetFilename="*ntds.dit"
| table host user CommandLine

## Query Explanation
Identifies NTDS database extraction for credential dumping.
