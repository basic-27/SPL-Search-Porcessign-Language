# Access Permission Modification

## Scenario Explanation
Detect modification of file permissions.

## SPL Query
index=windows_logs EventCode=4670
| table host user Object_Name

## Query Explanation
Identifies changes to object permissions which may indicate persistence or evasion.
