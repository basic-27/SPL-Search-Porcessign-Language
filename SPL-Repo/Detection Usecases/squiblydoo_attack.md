# Squiblydoo Attack

## Scenario Explanation
Detect regsvr32 loading remote COM scriptlets.

## SPL Query
index=sysmon Image="*regsvr32.exe" CommandLine="*scrobj.dll*"
| table host user CommandLine

## Query Explanation
Identifies Squiblydoo technique using regsvr32.
