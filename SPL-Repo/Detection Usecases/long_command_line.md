# Unusually Long Command Line

## Scenario Explanation
Detect abnormally long command lines.

## SPL Query
index=sysmon EventCode=4688
| eval len_cmd=len(CommandLine)
| stats avg(len_cmd) as avg max(len_cmd) as max by host
| where max > avg*10

## Query Explanation
Compares command length to average to detect anomalies.
