# Interactive Logins from Service Accounts

## Scenario Explanation
Detect service accounts logging in interactively.

## SPL Query
index=auth_logs user=svc_*
| stats earliest(_time) as first_login latest(_time) as last_login by user dest

## Query Explanation
Tracks login times of service accounts to identify misuse.
