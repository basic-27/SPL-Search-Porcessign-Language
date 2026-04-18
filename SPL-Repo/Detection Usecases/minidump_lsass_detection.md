# MiniDump LSASS Detection

## Scenario Explanation
Detect minidump access to LSASS process.

## SPL Query
index=sysmon EventCode=10 TargetImage="*lsass.exe"
| search CallTrace="*dbghelp.dll*" OR CallTrace="*dbgcore.dll*"
| table host SourceImage

## Query Explanation
Identifies LSASS memory access using debugging libraries.
