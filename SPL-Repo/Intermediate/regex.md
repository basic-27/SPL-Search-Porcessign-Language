
Regular Expressions (Regex) in SPL

Regular Expressions (Regex) in Splunk are used for pattern matching, filtering, and extracting data from logs. They allow you to search for complex patterns that cannot be achieved using simple keywords or wildcards.
In SPL, regex is widely used in:
•	regex command (filtering)
•	rex command (field extraction)
•	eval functions like match() and replace() (Splunk Docs)
 In simple terms:
Regex helps you find patterns inside raw logs.


Why Use Regex in SPL?
Regex is useful when:
•	You want to detect specific patterns (IPs, emails, hashes, etc.)
•	You need advanced filtering beyond basic search
•	You want to extract values from unstructured logs
•	You are performing threat hunting (e.g., detecting attack tools, payloads)


Example use case:
index=web_logs
| regex user_agent="(?i)(sqlmap|nmap|nikto)"
Detects traffic from known hacking tools (epicdetect.io)


Common Regex Commands in SPL
1. regex (Filtering Command)
Used to filter events based on regex patterns
index=logs
| regex user="^admin.*"
 Shows users starting with "admin"
 Note:
Supports != but not NOT inside regex (Splunk Docs)


2. rex (Field Extraction)
Used to extract fields from raw logs
index=logs
| rex "user=(?<username>\w+)"
 Extracts username from raw logs


3. eval with Regex Functions
 match()
| eval is_valid=if(match(user,"^[a-zA-Z0-9]+$"),"valid","invalid")
 Checks if username is alphanumeric
replace()
| eval clean_ip=replace(ip,"\d{1,3}$","xxx")
 Masks last octet of IP


Basic Regex Syntax (Cheat Sheet)
Here are the most important regex patterns you’ll use:
Pattern	Meaning	Example
.	Any single character	a.b → acb, aab
\d	Digit (0–9)		\d+ → 123
\w	Word character 		(a-z, A-Z, 0-9, _)	\w+ → user1
\s	Whitespace		space, tab
*	0 or more occurrences	a*
+	1 or more occurrences	a+
?	Optional (0 or 1)	colou?r
[]	Character set		[abc]
[^ ]	Not in set		[^xyz]
^	Start of string		^admin
$	End of string		error$
{n}	Exact count		\d{3}
{n,}	Minimum count		\d{2,}
 These are commonly referenced in Splunk regex cheat sheets (Splunk)
Example 1: Find IP Addresses
index=logs
| regex _raw="\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"
 Matches IPv4 addresses


Example 2: Detect Failed Login Users
index=windows_logs EventCode=4625
| rex "Account Name:\s+(?<user>\w+)"
| stats count by user


Example 3: Extract Email Domain
index=logs
| rex field=email "@(?<domain>.*)"
| stats count by domain


Example 4: Case-Insensitive Matching
index=web_logs
| regex url="(?i)login"
 Matches login, LOGIN, Login, etc.


Advanced Example (SOC Use Case)
index=web_logs
| regex user_agent="(?i)(sqlmap|nmap|nikto|metasploit)"
| stats count by src_ip, user_agent
 Detects suspicious scanning tools in traffic
 

Key Tips for Using Regex in SPL
•	Use (?i) → for case-insensitive search
•	Escape special characters → \. instead of .
•	Prefer rex → for extraction, regex → for filtering
•	Test regex patterns before using in production
•	Regex in Splunk uses PCRE (Perl Compatible Regex) (Splunk Docs)

When NOT to Use Regex
•	When simple field search works (faster)
•	When performance is critical (regex is heavier)
•	When normalized fields already exist

