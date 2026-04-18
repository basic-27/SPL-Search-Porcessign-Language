# Identifying Web Users by Country

## Scenario Explanation
Identify geographic distribution of users.

## SPL Query
index=web sourcetype=access_combined
| iplocation clientip
| stats dc(clientip) by Country

## Query Explanation
Uses iplocation to map IPs and counts unique users per country.
