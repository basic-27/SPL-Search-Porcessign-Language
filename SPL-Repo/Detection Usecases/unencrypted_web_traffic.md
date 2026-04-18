# Unencrypted Web Traffic

## Scenario Explanation
Detect traffic not using HTTPS.

## SPL Query
index=firewall_logs dest_port!=443
| table src_ip dest_ip dest_port

## Query Explanation
Filters non-HTTPS traffic.
