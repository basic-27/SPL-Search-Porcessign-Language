**correlation**



Introduction



In a typical Security Operations Center (SOC), massive volumes of logs are generated continuously—often 1–2 lakh (100k–200k) events within just a few seconds. Manually analyzing such a large amount of data is not feasible.



To solve this, SIEM platforms like Splunk provide a powerful feature called Correlation Rules.





**What are Correlation Rules?**



Correlation rules are predefined logic or conditions that continuously monitor incoming logs to identify suspicious patterns or security incidents.



In simple terms:

**Correlation Rule = Condition + Timeframe + Alert**



**How Correlation Rules Work**





1. A user defines a condition using SPL
2. A time interval is set (e.g., every 5 seconds, 1 minute, etc.)
3. The system continuously checks incoming logs against this condition
4. If matching events are found → an alert is triggered
5. Analysts investigate the alert for potential threats



**This enables real-time detection of security incidents.**



**Why Correlation Rules are Important**

* Detect threats automatically
* Reduce manual workload
* Enable real-time monitoring
* Improve incident response time
* Identify multi-stage attacks





some examples are:



**Successful Login After Multiple Failures**



**index=windows\_logs (EventCode=4625 OR EventCode=4624)**

**| stats count(eval(EventCode=4625)) as failed**

&#x20;       **count(eval(EventCode=4624)) as success by user, src**

**| where failed > 5 AND success > 0**



Detects:

Account compromise (attacker finally logs in after several failed attempts)





**Port Scanning Detection**



**index=firewall\_logs**

**| stats dc(dest\_port) as unique\_ports by src**

**| where unique\_ports > 50**



Detects:

A source IP scanning multiple ports (reconnaissance activity)





**Multiple Login Locations (Impossible Travel)**





**index=authentication\_logs action=success**

**| stats dc(country) as location\_count by user**

**| where location\_count > 2**



Detects:

User logging in from multiple countries in a short time.





there are many other scenarios for understanding this topic deeply. but there are some key fileds that you should make note of wile creating a correlation rule they are:



* Search Query (SPL) → Defines detection logic
* Time Window → Defines how often it runs
* Threshold → Defines when to trigger alert
* Trigger Condition → When alert should fire
* Alert Action → Email, ticket, dashboard alert



each rule has different timeframes or same according to the administrators setup and response actions may vary one to one according to the severity or importance of that event or alert. we can even map each case with MITRE ATT\&CK framework for understanding the phase of the attack.

