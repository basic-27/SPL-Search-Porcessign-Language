# Windows Defender Tampering

## Scenario Explanation
Detect attempts to disable Windows Defender.

## SPL Query
index=sysmon Image="*sc.exe"
| search CommandLine="*WinDefend*"
| table host user CommandLine

## Query Explanation
Identifies service control commands targeting Defender.
