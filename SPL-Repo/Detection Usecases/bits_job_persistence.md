# BITS Job Persistence

## Scenario Explanation
Detect persistence via BITS jobs.

## SPL Query
index=endpoint_logs process_name=bitsadmin.exe
| search process IN ("*create*","*addfile*","*resume*")
| table host user process

## Query Explanation
Finds suspicious BITS job creation commands.
