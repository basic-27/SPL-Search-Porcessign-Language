# NTFS ADS WMIC Execution

## Scenario Explanation
Detect ADS execution via WMIC.

## SPL Query
index=sysmon Image="*wmic.exe"
| regex CommandLine=".*:.*"
| table host user CommandLine

## Query Explanation
Identifies WMIC usage with ADS syntax.
