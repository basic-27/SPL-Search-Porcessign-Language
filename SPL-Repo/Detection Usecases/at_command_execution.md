# AT Command Execution

## Scenario Explanation
Detect usage of at.exe for scheduled execution.

## SPL Query
index=sysmon Image="*at.exe"
| table host user CommandLine

## Query Explanation
AT command is used for scheduling tasks, often abused.
