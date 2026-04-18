**timechart**



Introduction

The `timechart` command is used to create time-based statistical charts.



Timechart = Statistics over time



**Basic Syntax**

... | timechart <function> by <field>



Examples



Events over time

**index=windows\_logs**

**| timechart count**



Failed logins

**index=windows\_logs EventCode=4625**

**| timechart count**



With span

**index=windows\_logs**

**| timechart span=5m count**



Traffic by source

**index=firewall\_logs**

**| timechart count by src**



**Notes**

\- Requires \_time field

\- Useful for trends and dashboards



