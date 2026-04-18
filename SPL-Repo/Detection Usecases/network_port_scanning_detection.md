# Network Port Scanning Detection

## Scenario Explanation
Detect hosts scanning multiple ports in short duration.

## SPL Query
index=firewall_logs
| stats dc(dest_port) as port_count by src_ip
| where port_count > 100

## Query Explanation
Counts distinct destination ports per source IP. High count indicates scanning.
