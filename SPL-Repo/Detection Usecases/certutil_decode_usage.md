# Certutil Decode Usage

## Scenario Explanation
Detect decoding of files using certutil.

## SPL Query
index=endpoint_logs process_name=certutil.exe
| search process="*decode*"
| table host user process

## Query Explanation
Detects decoding of potentially malicious files.
