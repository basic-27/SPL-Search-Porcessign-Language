# Network Share Removal

## Scenario Explanation
Detect deletion of network shares to hide activity.

## SPL Query
index=sysmon Image="*net.exe"
| search CommandLine="*delete*"
| table host user CommandLine

## Query Explanation
Detects removal of shared resources via command line.
