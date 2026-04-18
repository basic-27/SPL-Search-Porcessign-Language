When it comes to basic commands in SPL, there isn’t a heavy learning curve at the beginning. Instead of focusing only on commands, it’s more important to get familiar with normalized fields in Splunk. These fields follow a standardized naming convention, which helps in correlating logs across different devices (like Windows, firewalls, proxies, etc.) for better visibility and analysis.

By using normalized fields—especially in solutions like Splunk Enterprise Security—you can write queries that work across multiple data sources instead of being limited to a single device type. This makes your investigations faster, more consistent, and easier to scale.

Below are some commonly used normalized fields you should remember:



**Common Normalized Fields in SPL**

* src → Represents the *source IP address* from where the activity originated
* dest → Represents the *destination IP address* where the traffic is going
* src\_port → Source port number of the connection
* dest\_port → Destination port number of the connection
* user → Username associated with the activity or event
* action → Outcome of the event (e.g., allowed, blocked, success, failure)
* status → Indicates the result/status of an event (similar to action but more descriptive in some logs)
* bytes → Amount of data transferred during the event
* protocol → Network protocol used (e.g., TCP, UDP, ICMP)
* app → Application involved in the traffic (e.g., HTTP, SSH)
* signature → Name/ID of a detected rule or alert (used in IDS/IPS logs)
* severity → Level of importance or risk (e.g., low, medium, high, critical)
* category → Type of activity (e.g., authentication, network traffic, malware)
* host → System or device that generated the log
* timestamp (\_time) → Time at which the event occurred



Instead of memorizing too many commands initially, focus on **understanding and using normalized fields effectively**. Once you’re comfortable with these, writing SPL queries and correlating events across multiple log sources becomes much easier and more powerful.

