# SQL Tuning Advisory:

in situations where the Database become slow, or transactions have stopped, but we can see there is no error in alert log, or there is no space issue like no space left in FRA size, ASM Disk group space, OS Partition, or there are no issues in listener, tnsname connectivity, there is no issues in processes parameter etc, basically these common issues are not there, but still the database has gotten slow, there is a huge load on CPU, RAM the issue is most like on SQL. So then what will we do. We will generate a report.

Now, AWR and ASH Reports are really lengthy reports as we have seen, we would need a huge amount of time to generate them, analyses them. But we don't have much time, and customers can't do any transactions, we will need to do something fast. In that time SQL Tuning Advisory is the tool to use.

## When to run SQL Tuning Advisory:

This is specially to look into the execution of an SQL Query. We can find those SQL Queries which is looking huge amount of time to execute

### Query to see Long Running Queries (LRTs or Long Running Transactions):

```sql
SELECT sid, opnane, totalwork, sofar, ROUND(sofar/totalwork*100,2) as pct_done, time_renaining, ROUND(t ime_remaining/60,2) as min_remaining FROM v$session_longops WHERE time_renaining > 0 ORDER BY start_time DESC;
```

In situations where an SQL query which was which originally took something like 18 seconds to run now it's taking one minute two minutes to run in those situation we can use SQL tuning advisory we can also we can find those SQL from from performance views dynamic performance views like v$sql, and v$session_longops and from AWS report to find those SQL then we need to see those SQL from SQL tuning on advisory to find out what's the issue and tune them in that way.


