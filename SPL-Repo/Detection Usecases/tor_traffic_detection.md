# TOR Traffic Detection

## Scenario Explanation
Detect TOR network usage.

## SPL Query
index=network sourcetype=firewall_data app=tor
| table _time src_ip dest_ip

## Query Explanation
Filters firewall logs where TOR traffic is identified.
