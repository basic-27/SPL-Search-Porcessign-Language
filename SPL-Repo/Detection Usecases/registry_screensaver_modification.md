# Registry Screensaver Modification

## Scenario Explanation
Detect registry changes related to screensaver execution.

## SPL Query
index=sysmon TargetObject="*SCRNSAVE.EXE*"
| table host user TargetObject

## Query Explanation
Attackers may use screensavers for persistence.
