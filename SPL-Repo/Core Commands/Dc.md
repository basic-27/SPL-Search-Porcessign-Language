**dc (Distinct Count)**



**Description**: Counts unique values of a field



Example:



**index=firewall\_logs**

**| stats dc(dest\_port) as unique\_ports by src**



Shows how many unique destination ports each source IP connected to

