# LOLBAS ADS Execution

## Scenario Explanation
Detect Living-off-the-Land binaries executing ADS payloads.

## SPL Query
index=sysmon CommandLine="*:*"
| table host user CommandLine

## Query Explanation
General detection for ADS usage across LOLBAS tools.
