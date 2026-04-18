# COM Hijacking

## Scenario Explanation
Detect modification of COM registry keys.

## SPL Query
index=sysmon TargetObject="*\CLSID\*"
| table host user TargetObject

## Query Explanation
COM hijacking allows persistence or privilege escalation.
