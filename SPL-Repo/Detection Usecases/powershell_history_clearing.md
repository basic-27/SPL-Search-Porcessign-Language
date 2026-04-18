# PowerShell History Clearing

## Scenario Explanation
Detect deletion of PowerShell history.

## SPL Query
index=sysmon CommandLine="*ConsoleHost_history.txt*"
| table host user CommandLine

## Query Explanation
Identifies attempts to clear command history.
