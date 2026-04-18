# Services Launching CMD

## Scenario Explanation
Detect services spawning cmd.exe which may indicate persistence or privilege escalation.

## SPL Query
index=sysmon ParentImage="*services.exe" Image="*cmd.exe"
| table host user ParentImage Image CommandLine

## Query Explanation
Identifies command shell spawned by service manager, often abused by attackers.
