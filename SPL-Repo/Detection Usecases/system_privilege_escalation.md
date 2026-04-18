# System Privilege Escalation

## Scenario Explanation
Detect SYSTEM privilege escalation techniques.

## SPL Query
index=sysmon (Image="*cmd.exe" AND CommandLine="*pipe*")
| table host user CommandLine

## Query Explanation
Finds commands attempting privilege escalation.
