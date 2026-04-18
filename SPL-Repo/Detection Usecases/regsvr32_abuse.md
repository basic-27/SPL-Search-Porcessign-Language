# Regsvr32 Abuse

## Scenario Explanation
Detect regsvr32 used to execute remote scripts.

## SPL Query
index=sysmon Image="*regsvr32.exe"
| table host user CommandLine

## Query Explanation
Regsvr32 can execute scripts bypassing application controls.
