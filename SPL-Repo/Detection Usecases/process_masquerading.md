# Process Masquerading

## Scenario Explanation
Detect processes running from unexpected paths.

## SPL Query
index=sysmon process_name IN ("svchost.exe","lsass.exe","explorer.exe")
| where NOT like(process_path,"C:\Windows\%")
| table host process_name process_path

## Query Explanation
Detects legitimate process names running from suspicious locations.
