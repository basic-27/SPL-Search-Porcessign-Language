# Permission Group Discovery

## Scenario Explanation
Detect enumeration of user/group permissions using net commands.

## SPL Query
index=sysmon Image="*net.exe"
| search CommandLine="* group*" OR CommandLine="* user*"
| table host user CommandLine

## Query Explanation
Identifies usage of net commands for enumerating users/groups.
