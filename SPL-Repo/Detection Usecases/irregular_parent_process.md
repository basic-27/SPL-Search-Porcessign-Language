# Irregular Parent Process

## Scenario Explanation
Detect processes with abnormal parent relationships.

## SPL Query
index=sysmon
| where ParentImage!="expected_parent"
| table host Image ParentImage

## Query Explanation
Flags processes with unusual parent process.
