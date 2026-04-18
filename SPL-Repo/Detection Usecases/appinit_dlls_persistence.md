# AppInit DLL Persistence

## Scenario Explanation
Detect registry modification of AppInit DLLs for persistence.

## SPL Query
index=sysmon TargetObject="*AppInit_DLLs*"
| table host user TargetObject

## Query Explanation
Detects changes to registry keys used to load DLLs into processes.
