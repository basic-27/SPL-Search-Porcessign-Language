# Logon Script Persistence

## Scenario Explanation
Detect registry modification for persistence via logon scripts.

## SPL Query
index=sysmon TargetObject="*UserInitMprLogonScript*"
| table host user TargetObject

## Query Explanation
Detects persistence via registry keys.
