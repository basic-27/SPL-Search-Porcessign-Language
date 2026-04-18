# Disable UAC

## Scenario Explanation
Detect registry changes disabling UAC.

## SPL Query
index=sysmon CommandLine="*reg.exe*Policies\System*"
| table host user CommandLine

## Query Explanation
Finds registry modifications affecting UAC settings.
