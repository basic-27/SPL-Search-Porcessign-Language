# Windows Audit Log Tampering

## Scenario Explanation
Detect if Windows audit logs are cleared or tampered by attackers.

## SPL Query
index=wineventlog (EventCode=1102 OR EventCode=1100 OR EventCode=104)
| stats count by host EventCode

## Query Explanation
Searches for log clearing event codes and groups them by host.
