# Winlogon CMD Execution

## Scenario Explanation
Detect command execution from winlogon process.

## SPL Query
index=sysmon ParentImage="*winlogon.exe" Image="*cmd.exe"
| table host user CommandLine

## Query Explanation
Flags command prompt launched from login process indicating privilege abuse.
