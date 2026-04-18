# CMSTP Execution

## Scenario Explanation
Detect suspicious usage of cmstp.exe.

## SPL Query
index=sysmon Image="*cmstp.exe"
| table host user CommandLine

## Query Explanation
CMSTP can be abused for malware installation.
