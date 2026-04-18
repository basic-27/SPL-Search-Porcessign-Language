# Slow Web Content

## Scenario Explanation
Detect slow loading web pages.

## SPL Query
index=web_logs
| stats avg(response_time) by uri
| sort -avg(response_time)

## Query Explanation
Finds endpoints with high response time.
