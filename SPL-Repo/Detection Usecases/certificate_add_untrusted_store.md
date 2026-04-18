# Certificate Added to Untrusted Store

## Scenario Explanation
Detect suspicious certificate additions.

## SPL Query
index=endpoint_logs process_name=certutil.exe
| search process="*-addstore*"
| table host user process

## Query Explanation
Identifies certutil usage adding certificates.
