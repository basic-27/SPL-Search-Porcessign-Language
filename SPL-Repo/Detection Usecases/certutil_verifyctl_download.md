# Certutil VerifyCtl Download

## Scenario Explanation
Detect certutil download via verifyctl.

## SPL Query
index=endpoint_logs process_name=certutil.exe
| search process="*verifyctl*" AND process="*split*"
| table host user process

## Query Explanation
Detects alternate certutil download method.
