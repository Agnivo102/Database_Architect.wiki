# SQL Tuning Advisory:

in situations where the Database become slow, or transactions have stopped, but we can see there is no error in alert log, or there is no space issue like no space left in FRA size, ASM Disk group space, OS Partition, or there are no issues in listener, tnsname connectivity, there is no issues in processes parameter etc, basically these common issues are not there, but still the database has gotten slow, there is a huge load on CPU, RAM the issue is most like on SQL. So then what will we do. We will generate a report.

Now, AWR and ASH Reports are really lengthy reports as we have seen, we would need a huge amount of time to generate them, analyses them. But we don't have much time, and customers can't do any transactions, we will need to do something fast. In that time SQL Tuning Advisory is the tool to use.

## When to run SQL Tuning Advisory:

This is specially to look into the execution of an SQL Query. We can find those SQL Queries which is looking huge amount of time to execute

In situations where an SQL query which was which originally took something like 18 seconds to run now it's taking one minute two minutes to run in those situation we can use SQL tuning advisory we can also we can find those SQL from from performance views dynamic performance views like v$sql, and v$session_longops and from AWS report to find those SQL then we need to see those SQL from SQL tuning on advisory to find out what's the issue and tune them in that way.

### Important queries to see Long Running Queries (LRTs or Long Running Transactions) and the SQLs run by different users:

```sql
SELECT sid, opname, totalwork, sofar, ROUND(sofar/totalwork*100,2) as pct_done, time_remaining, ROUND(time_remaining/60,2) as min_remaining FROM v$session_longops WHERE time_remaining > 0 ORDER BY start_time DESC;
```

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/82662548-9be8-451c-85ee-25374442107e" />

***

This is an example, we currently dont have any currently runnning query so we removed the where clause to bring this. 
This query below gives a live progress report of active, long-running Oracle database operations—sorted so the longest-running ones appear at the top.

### All currently running Active LRT details:

```sql
SELECT
    l.sid,
    l.serial# AS serial,
    s.username,
    l.sql_id,
    NVL(c.command_name, 'UNKNOWN') AS sql_type,
    l.opname,
    l.target,
    l.totalwork,
    l.sofar,
    ROUND((l.sofar / NULLIF(l.totalwork, 0)) * 100, 2) AS pct_done,
    ROUND(l.elapsed_seconds / 60, 2) AS elapsed_min,
    ROUND(l.time_remaining / 60, 2) AS remaining_min,
    TO_CHAR(l.start_time, 'DD-MON-YYYY HH24:MI:SS') AS start_time,
    s.event AS wait_event,
    SUBSTR(q.sql_text, 1, 100) AS sql_text
FROM v$session_longops l
LEFT JOIN v$session s
    ON l.sid = s.sid
   AND l.serial# = s.serial#
   AND l.con_id = s.con_id
LEFT JOIN v$sql q
    ON l.sql_id = q.sql_id
   AND s.sql_child_number = q.child_number
   AND s.con_id = q.con_id
LEFT JOIN v$sqlcommand c
    ON q.command_type = c.command_type
WHERE l.time_remaining > 0
  AND l.totalwork > 0
  AND l.sofar < l.totalwork
ORDER BY l.elapsed_seconds DESC;
```

### Historical run queries from an user:

```sql
SELECT 
    s.username,
    s.sql_id,
    s.last_seen,
    t.sql_text
FROM (
    SELECT 
        u.username,
        h.sql_id,
        MAX(h.sample_time) AS last_seen
    FROM 
        dba_hist_active_sess_history h
    JOIN 
        dba_users u ON h.user_id = u.user_id
    WHERE 
        u.username = 'USERNAME'
    GROUP BY 
        u.username, 
        h.sql_id
) s
JOIN 
    dba_hist_sqltext t ON s.sql_id = t.sql_id
ORDER BY 
    s.last_seen DESC;
```


## First step to do after finding such SQL:

With these queries we can get those query Ids which are taking huge time and resources and impacting the database performance. We can take the sql id and find the sql text from it:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c8d458ee-5bd1-4105-8dac-903c1b5b3d63" />

***

Then we need to give the sql to the application team and tell that this sql is taking huge time and resources and impacting the database performance and should we kill this query. This is the first step, If they said yes we will kill the query like we know how:

```sql
//To get the sid and serial# id
SELECT sid, serial#, username, status, last_call_et
FROM v$session
WHERE sql_id = 'sql_id'
  AND status = 'ACTIVE';

//To kill the entire session
ALTER SYSTEM KILL SESSION 'sid, serial#' IMMEDIATE; 

//To kill the SQL
ALTER SYSTEM CANCEL SQL 'sid, serial#, sql_id'; 
```

## If this type of issue persists:

If this issue persists and comes many times we nned to tune them then. Use SQL Tuning Advisory then.

# Generate SQL Tuning Advisory Report:

Go to this location and run this like others:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e5bd228d-e64b-401b-a2b1-59ba8f52b414" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fea44790-8932-40b0-8efa-56d5f8a3a762" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1ef0aabb-6b3b-443f-8f48-1d64169b803d" />

***

It is showing the 15 most resource expensive SQL currently in the database. Then we will have to give the sql id of the3 one we want to see.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3d4481b7-0e88-41c2-a60a-9cdb02fd94bf" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8ebbdae1-b653-4b62-afb7-b4585b2855cf" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/56156b80-e08e-4d04-96e8-f98bdbf4397d" />

***

See it give some recommendations.

# Generate the SQL Running details statistics manually:

Sometimes the report or the automated way will be slower, that time we can do that manually.



