# Scheduled Task Creation

## Scenario Explanation
Detect suspicious scheduled task file creation.

## SPL Query
index=sysmon TargetFilename="*\Tasks\*"
| table host user TargetFilename

## Query Explanation
Scheduled tasks are used for persistence.
