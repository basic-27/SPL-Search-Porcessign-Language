# Log Volume Trending

## Scenario Explanation
Monitor application log trends.

## SPL Query
index=apps
| timechart span=1m count by host

## Query Explanation
Shows event count per host over time.
