# BCDEdit Modification Detection

## Scenario Explanation
Detect boot config changes.

## SPL Query
index=endpoint_logs process_name=bcdedit.exe
| search process="*recoveryenabled*"
| table host user process

## Query Explanation
Identifies modifications to recovery settings.
