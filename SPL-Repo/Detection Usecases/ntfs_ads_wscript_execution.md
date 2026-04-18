# NTFS ADS Wscript Execution

## Scenario Explanation
Detect ADS execution using wscript/cscript.

## SPL Query
index=sysmon Image IN ("*wscript.exe","*cscript.exe")
| regex CommandLine=".*:.*"
| table host user CommandLine

## Query Explanation
Detects script execution from alternate streams.
