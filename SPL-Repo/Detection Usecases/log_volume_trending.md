# Log Volume Trending

## Scenario Explanation
Monitor log volume over time.

## SPL Query
index=app_logs
| timechart count by host

## Query Explanation
Visualizes log trends.
