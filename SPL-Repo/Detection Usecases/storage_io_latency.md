# Storage IO Latency

## Scenario Explanation
Detect storage performance issues.

## SPL Query
index=main sourcetype=iostat
| timechart avg(latency) by host

## Query Explanation
Tracks average disk latency per host.
