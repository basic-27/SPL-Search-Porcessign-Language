# Remote Thread Creation

## Scenario Explanation
Detect remote thread creation used in process injection.

## SPL Query
index=sysmon EventCode=8
| table host TargetImage TargetProcessId

## Query Explanation
Identifies thread injection into other processes.
