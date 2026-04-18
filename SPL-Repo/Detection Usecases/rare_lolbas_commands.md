# Rare LOLBAS Commands

## Scenario Explanation
Detect rare usage of living-off-the-land binaries.

## SPL Query
index=sysmon
| stats count by Image CommandLine
| eventstats avg(count) as avg stdev(count) as stdev
| eval threshold=avg-(stdev*1.5)
| where count < threshold

## Query Explanation
Finds uncommon command usage patterns indicating anomalies.
