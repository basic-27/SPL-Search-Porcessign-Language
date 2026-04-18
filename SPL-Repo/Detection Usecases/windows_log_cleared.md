# Windows Log Cleared

## Scenario Explanation
Detect clearing of Windows logs.

## SPL Query
index=windows EventCode=1102
| table _time host user

## Query Explanation
Identifies when security logs are cleared.
