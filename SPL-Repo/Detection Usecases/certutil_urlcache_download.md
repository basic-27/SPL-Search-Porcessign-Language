# Certutil URLCache Download

## Scenario Explanation
Detect file download using certutil.

## SPL Query
index=endpoint_logs process_name=certutil.exe
| search process="*urlcache*" AND process="*split*"
| table host user process

## Query Explanation
Finds certutil usage for downloading files.
