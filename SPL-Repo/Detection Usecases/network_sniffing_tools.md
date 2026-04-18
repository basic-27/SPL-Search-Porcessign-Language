# Network Sniffing Tools Detection

## Scenario Explanation
Detect execution of sniffing tools.

## SPL Query
index=sysmon Image IN ("*tcpdump*","*wireshark*","*tshark*")
| table host user Image

## Query Explanation
Identifies known sniffing tool usage.
