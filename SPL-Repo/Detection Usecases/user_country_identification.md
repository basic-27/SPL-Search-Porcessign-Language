# User Country Identification

## Scenario Explanation
Identify users by geographic location.

## SPL Query
index=web_logs
| iplocation clientip
| stats dc(clientip) by Country

## Query Explanation
Maps IP addresses to countries.
