# Credential Search in Registry

## Scenario Explanation
Detect searching for passwords in registry.

## SPL Query
index=sysmon CommandLine="*reg*query*password*"
| table host user CommandLine

## Query Explanation
Detects registry queries searching for credentials.
