# Same Hash Different Names

## Scenario Explanation
Detect binaries with same hash but different filenames.

## SPL Query
index=sysmon
| stats dc(Image) as count values(Image) by Hashes
| where count > 1

## Query Explanation
Detects renamed binaries used for evasion.
