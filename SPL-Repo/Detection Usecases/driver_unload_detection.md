# Driver Unload Detection

## Scenario Explanation
Detect unloading of security drivers.

## SPL Query
index=sysmon Image="*fltMC.exe" CommandLine="*unload*"
| table host user CommandLine

## Query Explanation
Attackers unload drivers to evade detection.
