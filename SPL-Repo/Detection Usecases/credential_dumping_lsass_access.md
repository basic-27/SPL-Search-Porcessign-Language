# Credential Dumping LSASS Access

## Scenario Explanation
Detect processes accessing LSASS memory.

## SPL Query
index=sysmon EventCode=10 TargetImage="*lsass.exe"
| table host user SourceImage GrantedAccess

## Query Explanation
Flags processes requesting access to LSASS for credential dumping.
