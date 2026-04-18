# Shadow Copy Deletion via Vssadmin

## Scenario Explanation
Detect deletion of shadow copies (ransomware behavior).

## SPL Query
index=sysmon Image="*vssadmin.exe" CommandLine="*delete shadows*"
| table host user CommandLine

## Query Explanation
Detects removal of backup snapshots.
