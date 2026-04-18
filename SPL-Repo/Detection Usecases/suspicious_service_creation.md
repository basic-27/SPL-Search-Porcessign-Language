# Suspicious Service Creation

## Scenario Explanation
Detect services created in unusual paths.

## SPL Query
index=wineventlog EventCode=7045
| search Service_File_Name!="C:\Windows\*"
| table host Service_Name Service_File_Name

## Query Explanation
Identifies services created outside standard directories.
