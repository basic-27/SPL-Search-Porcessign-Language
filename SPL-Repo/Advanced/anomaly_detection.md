**Anomaly Detection**



Anomaly Detection is one of the key use cases of Splunk. It involves identifying unusual patterns or behaviors that deviate from the normal baseline of systems, users, or network activity.



In a typical workflow:



* Logs are collected from multiple devices (Windows, firewall, VPN, etc.)
* These logs are parsed and converted into normalized fields
* SPL queries are used to analyze and extract meaningful insights
* Alerts are configured to detect abnormal or suspicious activity in real time





**What is an Anomaly?**



An anomaly is any activity that deviates from normal behavior.



Examples:



* CPU usage normally stays around 40%, but suddenly spikes to 90%
* VPN connections usually range between 500–600, but suddenly jump to 20,000
* A user logs in from one location daily but suddenly accesses from multiple countries



The goal is:

**Detect deviations from baseline behavior as early as possible.**



some examples are:



**High Failed Login Attempts (Brute Force Detection)**



**index=windows\_logs EventCode=4625**

**| stats count as failed\_attempts by user**

**| where failed\_attempts > 10**



**What it detects:**

Users experiencing unusually high failed login attempts (possible brute force attack)



**Unusual Spike in VPN Connections**



**index=vpn\_logs**

**| timechart span=1h count as connections**

**| where connections > 1000**



**What it detects:**

Abnormal increase in VPN connections compared to normal baseline.



**Unusual Number of Ports Accessed (Port Scanning)**



**index=firewall\_logs**

**| stats dc(dest\_port) as unique\_ports by src**

**| where unique\_ports > 50**



**What it detects:**

Source IP scanning multiple ports (possible reconnaissance activity).





**Data Exfiltration (High Data Transfer)**





**index=firewall\_logs**

**| stats sum(bytes) as total\_bytes by src**

**| where total\_bytes > 1000000000**



**What it detects:**

Unusually high data transfer from a source (possible data exfiltration).





so these are some anomalies that we observe nomrally in any environment.

