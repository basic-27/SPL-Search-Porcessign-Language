# Identifying Slow Web Content

## Scenario Explanation
Detect slow web endpoints.

## SPL Query
index=web sourcetype=access_combined
| stats avg(response_time) as avg_time by uri
| sort -avg_time

## Query Explanation
Calculates average response time per URI and sorts descending.
