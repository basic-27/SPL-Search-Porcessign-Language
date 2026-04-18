**transactions**



Introduction

The `transaction` command in Splunk is used to group multiple related events into a single transaction.



Transaction = Combining multiple events into one meaningful session



Basic Syntax

... | transaction <field>



Examples



Group by user

**index=windows\_logs**

**| transaction user**



Login session tracking

**index=windows\_logs (EventCode=4624 OR EventCode=4634)**

**| transaction user startswith=(EventCode=4624) endswith=(EventCode=4634)**



Limit by time

**index=web\_logs**

**| transaction session\_id maxspan=10m**



Key Fields

\- duration → total time

\- eventcount → number of events



Notes

\- Resource heavy command

\- Use carefully on large data



