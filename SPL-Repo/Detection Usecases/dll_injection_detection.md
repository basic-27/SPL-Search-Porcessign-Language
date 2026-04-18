# DLL Injection Detection

## Scenario Explanation
Detect DLL injection techniques.

## SPL Query
index=sysmon Image="*rundll32.exe"
| table host user CommandLine

## Query Explanation
Detects suspicious rundll32 execution patterns.
