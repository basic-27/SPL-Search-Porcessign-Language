# Host Discovery Commands

## Scenario Explanation
Detect system enumeration commands executed by attackers.

## SPL Query
index=sysmon Image IN ("*hostname.exe","*ipconfig.exe","*whoami.exe","*systeminfo.exe")
| table host user Image CommandLine

## Query Explanation
Identifies common reconnaissance commands.
