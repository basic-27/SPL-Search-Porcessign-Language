# Suspicious PowerShell Commands

## Scenario Explanation
Detect malicious PowerShell usage.

## SPL Query
index=windows EventCode=4104
| search ScriptBlockText="*iex*" OR ScriptBlockText="*download*"
| table Computer ScriptBlockText

## Query Explanation
Finds PowerShell commands indicating code execution or downloads.
