**lookup**



**Description**: Enriches data by matching with an external lookup table (like CSV)



Example:



index=firewall\_logs

| lookup ip\_info.csv src OUTPUT country

| table src, country



Adds country info to source IPs

