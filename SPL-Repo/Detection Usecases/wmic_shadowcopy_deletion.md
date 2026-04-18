# WMIC Shadow Copy Deletion

## Scenario Explanation
Detect shadow copy deletion using WMIC.

## SPL Query
index=sysmon Image="*wmic.exe" CommandLine="*shadowcopy delete*"
| table host user CommandLine

## Query Explanation
Detects backup deletion via WMIC.
