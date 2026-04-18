# Finding New Local Admin Accounts

## Scenario Explanation
Detect creation of admin accounts.

## SPL Query
index=windows_logs EventCode=4720 OR EventCode=4732
| stats count by user

## Query Explanation
Finds account creation and admin group addition events.
