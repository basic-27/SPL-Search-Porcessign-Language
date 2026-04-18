# NTFS ADS Rundll32 Execution

## Scenario Explanation
Detect ADS execution via rundll32.

## SPL Query
index=sysmon Image="*rundll32.exe"
| regex CommandLine=".*:.*"
| table host user CommandLine

## Query Explanation
Detects suspicious DLL execution from alternate streams.
