# Unusual Process Execution Paths

## Scenario Explanation
Detect processes running from suspicious directories.

## SPL Query
index=sysmon
| where NOT like(Image,"C:\Windows\%")
| table host Image CommandLine

## Query Explanation
Flags execution from non-standard directories.
