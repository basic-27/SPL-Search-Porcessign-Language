# Rogue DNS Detection

## Scenario Explanation
Detect DNS traffic to unauthorized servers.

## SPL Query
index=security sourcetype=cp_log protocol=53
| stats count by src_ip dest_ip

## Query Explanation
Identifies DNS traffic patterns outside expected servers.
