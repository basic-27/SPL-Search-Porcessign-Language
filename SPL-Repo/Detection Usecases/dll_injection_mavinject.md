# DLL Injection via Mavinject

## Scenario Explanation
Detect DLL injection using mavinject.

## SPL Query
index=sysmon Image="*mavinject.exe"
| table host user CommandLine

## Query Explanation
Detects use of mavinject for injection.
