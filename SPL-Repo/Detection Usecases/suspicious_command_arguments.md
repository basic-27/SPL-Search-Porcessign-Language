# Suspicious Command Arguments

## Scenario Explanation
Detect suspicious command-line arguments used by attackers.

## SPL Query
index=sysmon CommandLine="*-pw*" OR CommandLine="*sekurlsa*"
| table host user CommandLine

## Query Explanation
Identifies arguments commonly used in credential attacks.
