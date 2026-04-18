# Suspicious Child Process from Spoolsv/Conhost

## Scenario Explanation
Detect abnormal child processes spawned from system processes.

## SPL Query
index=sysmon (Image="*spoolsv.exe" OR Image="*conhost.exe")
| search ParentImage="*cmd.exe"
| table host Image ParentImage

## Query Explanation
Identifies suspicious parent-child relationships.
