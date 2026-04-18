# Service Account Login

## Scenario Explanation
Detect interactive login by service accounts.

## SPL Query
index=auth_logs user=svc_*
| stats count by user dest

## Query Explanation
Finds service account usage.
