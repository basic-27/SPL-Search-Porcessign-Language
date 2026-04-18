# Unusual Access Detection

## Scenario Explanation
Detect multiple failed logins followed by success.

## SPL Query
index=windows_logs (EventCode=4625 OR EventCode=4624)
| stats count(eval(EventCode=4625)) as failed count(eval(EventCode=4624)) as success by user
| where failed > 5 AND success > 0

## Query Explanation
Identifies accounts with repeated failures and eventual success.
