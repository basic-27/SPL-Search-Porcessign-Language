# Compiled HTML Execution

## Scenario Explanation
Detect execution of CHM files via hh.exe.

## SPL Query
index=sysmon Image="*hh.exe"
| table host user CommandLine

## Query Explanation
CHM files may contain malicious scripts executed via hh.exe.
