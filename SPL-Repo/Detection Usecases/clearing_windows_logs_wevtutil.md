# Clearing Windows Logs via Wevtutil

## Scenario Explanation
Detect attackers clearing logs using wevtutil.

## SPL Query
index=sysmon Image="*wevtutil.exe" CommandLine="*cl*"
| table _time host user CommandLine

## Query Explanation
Finds usage of wevtutil with clear log command.
