**stats**



**Description**: Performs aggregation (count, sum, avg, etc.) on data



Example:



**index=firewall\_logs**

**| stats count by src**



Counts events per source IP

