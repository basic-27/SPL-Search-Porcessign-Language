# Memory Utilization

## Scenario Explanation
Detect high memory usage.

## SPL Query
index=main sourcetype=vmstat
| stats max(memUsedPct) as mem_used by host
| where mem_used > 80

## Query Explanation
Finds hosts exceeding memory threshold.
