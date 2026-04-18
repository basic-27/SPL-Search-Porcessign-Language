# Webshell Process Tree

## Scenario Explanation
Detect commands executed from web server processes.

## SPL Query
index=sysmon ParentImage="*apache*" OR ParentImage="*nginx*"
| search Image="*.exe"
| table host ParentImage Image

## Query Explanation
Identifies system commands launched from web services.
