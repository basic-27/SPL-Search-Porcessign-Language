# NTFS ADS PowerShell Execution

## Scenario Explanation
Detect execution of Alternate Data Streams using PowerShell.

## SPL Query
index=sysmon Image="*powershell.exe"
| regex CommandLine=".*:.*"
| table host user CommandLine

## Query Explanation
Looks for colon usage in command lines indicating ADS execution.
