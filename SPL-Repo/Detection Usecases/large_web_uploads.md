# Large Web Uploads

## Scenario Explanation
Identify unusually large uploads indicating possible data exfiltration.

## SPL Query
index=web_logs
| where bytes_out > 35000000
| table _time src_ip uri bytes_out

## Query Explanation
Filters large outbound traffic and displays key fields.
