# User Login Activity Monitoring

## Scenario Explanation
Monitor user login patterns.

## SPL Query
index=windows_logs EventCode=4624
| stats count by user host

## Query Explanation
Tracks login events per user and host.
