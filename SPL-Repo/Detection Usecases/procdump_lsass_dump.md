# ProcDump LSASS Dump

## Scenario Explanation
Detect LSASS memory dump using procdump.

## SPL Query
index=sysmon Image="*procdump.exe" CommandLine="*lsass*"
| table host user CommandLine

## Query Explanation
Identifies usage of procdump targeting LSASS process.
