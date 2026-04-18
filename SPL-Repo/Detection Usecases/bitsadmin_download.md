# BITSAdmin File Download

## Scenario Explanation
Detect file downloads using bitsadmin.

## SPL Query
index=endpoint_logs process_name=bitsadmin.exe
| search process="*transfer*"
| table host user process

## Query Explanation
Identifies downloads initiated by bitsadmin.
