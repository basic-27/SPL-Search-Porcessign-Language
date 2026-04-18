# Certutil Certificate Extraction

## Scenario Explanation
Detect extraction or manipulation of certificates using certutil.

## SPL Query
index=endpoint_logs process_name=certutil.exe
| search process="*-exportPFX*"
| table host user process

## Query Explanation
Identifies certutil usage for exporting certificates.
