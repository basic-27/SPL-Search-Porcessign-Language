# LSASS Remote Thread Injection

## Scenario Explanation
Detect attempts to inject into LSASS process.

## SPL Query
index=sysmon EventCode=8 TargetImage="*lsass.exe"
| stats count by host TargetImage

## Query Explanation
Detects remote thread creation targeting LSASS.
