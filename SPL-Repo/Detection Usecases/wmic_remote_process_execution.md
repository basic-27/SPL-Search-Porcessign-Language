# WMIC Remote Process Execution

## Scenario Explanation
Detect remote execution using WMIC.

## SPL Query
index=sysmon Image="*wmic.exe" CommandLine="*process call create*"
| table host user CommandLine

## Query Explanation
Detects remote command execution via WMIC.
