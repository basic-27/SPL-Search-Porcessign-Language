# Bruteforce Attempt

## Scenario Explanation
Detect multiple failed login attempts.

## SPL Query
index=windows_logs EventCode=4625
| stats count by user
| where count > 10

## Query Explanation
Counts failed logins and flags high attempts.
