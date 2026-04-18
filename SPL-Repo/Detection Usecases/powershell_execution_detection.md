# PowerShell Execution Detection

## Scenario Explanation
Detect suspicious PowerShell executions that may indicate attacker activity.

## SPL Query
index=sysmon Image="*powershell.exe"
| table host user CommandLine

## Query Explanation
Captures all PowerShell executions to identify potentially malicious commands.
