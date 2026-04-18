# Task Manager LSASS Dump

## Scenario Explanation
Detect LSASS dump using Task Manager.

## SPL Query
index=sysmon TargetFilename="*lsass*.dmp" Image="*taskmgr.exe"
| table host user TargetFilename

## Query Explanation
Detects dump file creation for LSASS via Task Manager.
