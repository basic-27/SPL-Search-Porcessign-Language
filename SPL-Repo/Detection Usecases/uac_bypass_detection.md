# UAC Bypass Detection

## Scenario Explanation
Detect potential UAC bypass techniques.

## SPL Query
index=sysmon CommandLine="*fodhelper.exe*" OR CommandLine="*eventvwr.exe*"
| table host user CommandLine

## Query Explanation
Identifies processes commonly abused to bypass UAC.
