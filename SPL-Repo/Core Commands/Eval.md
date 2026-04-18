**eval**



**Description**: Creates or modifies fields using expressions



Example:



**index=firewall\_logs**

**| eval traffic\_mb = bytes/1024/1024**

**| table src, dest, traffic\_mb**



Converts bytes into MB

