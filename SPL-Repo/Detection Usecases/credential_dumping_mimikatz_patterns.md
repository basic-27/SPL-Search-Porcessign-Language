# Credential Dumping Mimikatz Patterns

## Scenario Explanation
Detect command-line patterns related to Mimikatz.

## SPL Query
index=sysmon CommandLine="*sekurlsa*" OR CommandLine="*logonpasswords*"
| table host user CommandLine

## Query Explanation
Identifies known Mimikatz command patterns.
