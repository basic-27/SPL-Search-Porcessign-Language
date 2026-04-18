# Create Local Admin Accounts

## Scenario Explanation
Detect creation of local admin users using net.exe.

## SPL Query
index=endpoint_logs process_name=net.exe OR process_name=net1.exe
| search process="*localgroup*" OR process="*/add*"
| table host user process

## Query Explanation
Identifies account creation and privilege escalation commands.
