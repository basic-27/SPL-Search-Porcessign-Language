# New Admin Accounts

## Scenario Explanation
Detect creation of administrator accounts.

## SPL Query
index=windows_logs EventCode=4720 OR EventCode=4732
| stats count by user

## Query Explanation
Tracks account creation and privilege assignment.
