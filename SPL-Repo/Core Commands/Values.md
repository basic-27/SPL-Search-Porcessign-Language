**values**



**Description**: Lists unique values of a field (instead of counting them)



Example:



**index=firewall\_logs**

**| stats values(dest\_port) by src**



Shows all destination ports accessed by each source IP

