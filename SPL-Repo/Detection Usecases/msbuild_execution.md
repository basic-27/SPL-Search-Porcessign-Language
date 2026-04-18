# MSBuild Execution Abuse

## Scenario Explanation
Detect execution of msbuild which may run malicious code.

## SPL Query
index=sysmon Image="*msbuild.exe"
| table host user CommandLine

## Query Explanation
MSBuild can execute embedded code, often abused by attackers.
