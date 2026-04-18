**where**



**Description**: Applies conditions (like filtering with logic, comparisons, etc.)



Example:



**index=windows\_logs**

**| stats count by user**

**| where count > 5**



Shows users with more than 5 events

