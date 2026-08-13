# Flowchart:

<pre>

┌──────────────────────────────────────────────────────────────┐
│             User Session (Update, Delete, Insert)            │     
│                    Generate Redo log + undo                  │     
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────┐             ──────────▶  Rollback
│  Undo Segment (store before image data    │           /
│         used by transactions)             │ ─────────● 
└───────────────────────────────────────────┘           \
                               │                          ──────────▶  Read consistancy
                               ▼
┌──────────────────────────────────────────────────────────────┐
│             Undo Tablespace (Contains undo segments          │   
│                  Datafiles store undo blocks                 │ ───────────▶ ORA-01555 risk
└──────────────────────────────────────────────────────────────┘
                               

</pre>

# Core Concepts:

### Undo Record:

The original data of the data block that has changed due to a transcation, the original data is copied and keep in a undo record in undotbs data file, inside undo tablespace. If there is any rollback this is used, and to maintain read consistency **(until the change is commited a lock is applied to the changed data block, in that time if anyone wants to read that data block, it will give the original data from the undo record. When there is commit the changed data block will be unlocked and the previous data in the undo record is deleted and readers see the new data. This is read consistency)**, recovery **(?)**.

### Undo Segment:

The segment containing undo records. Oracle automatically assigns undo segments during transaction for operation. 

### Read Consistency:

During transaction a lock is applied to the changed data block, in that time if anyone wants to read that data block, server process will give the original data from the undo record. When there is commit the changed data block will be unlocked, and readers see the new data. This is read consistency. So that readers and writters don't block each others. The previous data in the undo record will be deleted when the retention period of undo is expired after the commit. 

### Undo Retention:

Target retention time in seconds. 

### Tuned Retention:

Oracle adjust the retention based on workload and available space. Can be seen in dynamic view v$undostat.

### Active Extent:

Contains undo records for active transaction. This cannot be reused.

### Unexpired Extent:

Contains undo records of completed transactions whose retention period has not expired. May be needed for consistent reads **(?)** and flashback **(?)**. 

### Expired Extent (?):

Contains undo records of completed transactions whose retention period has expired.

### Retention garuntee:

Prevets reuse of enexpired undo extent, and don't let those data be deleted to give space for new undo records. Protects consistent reads **(?)** and flashback **(?)** but may cause DML failure when space is exhausted as it doesn't let the process delete the data in unexpired extent to get new space. 


# Associated Views and Parameter:

### v$undostat:  (?) Please explain this strange view and its columns. 

10 minute undo workload statistics, retention, errors and query duration. 

### v$transaction:

Active transaction, undo blocks, undo records, start time.

### v$rollstat:

Runtime statistics for rollback/undo segments. 

### v$rollname:

Maps rollback segment numbers to names.

### dba_undo_extents:

Undo extent status, active, unexpired, expired

### dba_rollback_segs:

Undo segement name, status and tablespace.

### dba_tablespaces:

Undo tablespace status and retention mode.

### dba_data_files:

Undo datafile size, autoextend and maximum size. 

### undo_tablespace:

Active undo tablespace parameter. 

### undo_retention:

Retention target in seconds.

### undo_management:

Auto or Manual; modern systems use Auto.

# Baseline Health check:

## Parameters:

**show parameter undo_management;**

**show parameter undo_tablespace;**

**show parameter undo_retention;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/af0f0a12-db51-4560-a37f-4624da692163" />

## Undo Tablespace and files:

select tablespace_name, status, contents, retention, bigfile, extent_management, segment_space_management from dba_tablespaces where contents='UNDO';

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/426e1e1a-5302-4b81-b53e-2d84a1b44bd3" />

select tablespace_name, file_id, file_name, bytes/1024/1024 as size_md, autoextensible, maxbytes/1024/1024 as maxsize_mb, status, online_status from dba_data_files where tablespace_name=(select upper(value) from v$parameter where name='undo_tablespace') order by file_id;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c9413ed8-6333-491e-bb7d-ab03a49ac2d9" />

## Undo extent status:

Select status, count(*) as extent_count, round(sum(bytes)/1024/1024, 2) as size_mb from dba_undo_extents where tablespace_name = (select upper(value) from v$parameter where name = 'undo_tablespace') group by status order by status;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bd744f5d-f523-453a-bfb1-cbdbcb934f22" />

## v$undostat summary:

Select begin_time, end_time, undoblks, txncount, maxquerylen, maxqueryid, tuned_undoretention, ssolderrcnt, nospaceerrcnt, unxpstealcnt, expstealcnt from v$undostat order by begin_time desc fetch first 24 rows only; 
**(?)**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/92b160fe-a184-4da8-81e5-b1ad5880c1b3" />


## Current Undo segment status:

Select segment_name, tablespace_name, status from dba_rollback_segs where tablespace_name = (select upper(value) from v$parameter where name='undo_tablespace') order by segment_name;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0541343d-cd77-4f30-95df-b2cf68af3c08" />

# Transaction and Rollback practical lab:

## Scenaro 1: Update rows and rollback:

### Step 1:  Create a lab table and insert data.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c0d29d25-0347-4aa2-a0fc-67d44768a3a4" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/13e0ebda-4329-4822-905f-887f423aaf2c" />

***

insert into undo_lab select level, 'original'||level, level * 100 from dual connect by level <=10000; **(?)**

### Step 2: Start a transaction and don't commit. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5d022ea6-3533-496b-aae7-4e1b26a42699" />

### Step 3: Find active transaction.

select s.sid, s.serial#, s.username, s.status, s.sql_id, t.start_time, t.used_ublk, t.used_urec, t.log_io, t.phy_io from v$transaction t inner join v$session s on s.taddr = t.addr order by t.used_ublk desc;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/019dbc31-afc6-4e47-bfb5-177feab6e828" />

### Step 4: Roll Back.

select count(*) from undo_lab where value like 'UPDATED%';

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/896ec0c2-da38-4f69-bcb9-d44e7ee6fe38" />

### Expected result: Zero rows remain with updated values.

# Undo retention and tuned retention:

## Check retention settings:

Show parameter undo_retention;

Select tablespace_name, retention from dba_tablespaces where contents = 'UNDO'; 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6a7130ee-329d-4f29-81af-2dcdb57d1fec" />

## Tuned retention trend:

Select begin_time, end_time, tuned_undoretention, maxquerylen, undoblks, txncount , ssolderrcnt, nospaceerrcnt from v$undostat where begin_time >= sysdate-1 order by begin_time;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/659bb5dc-51e6-4d1b-9d89-c2f03ba573aa" />

## Retention Garuntee:

Alter tablespace undotbs1 retention guarantee;

Select tablespace_name, retention from dba_tablespaces where tablespace_name = 'UNDOTBS1'; 

Alter tablespace undotbs1 retention noguarantee;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b1296916-99ec-46b9-9a24-c337cced679a" />

## Expired vs unexpired spaces:

Select status, round(sum(bytes)/1024/1024/1024, 2) as size_gb from dba_undo_extents where tablespace_name = 'UNDOTBS1' group by status order by status;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3734e802-75b7-47e2-aaec-79861f4fee44" />

# ORA-01555: Snapshot too old

## Reason:

A query needs an older version of a block but that undo record has been overwritten so oracle can't find that data. This raises the error ORA-01555. **(?)** 

## Common Causes:

Long running query.

High DML workload generating undo rapidly. 

Undo tablespace too long. 

Undo retention too low for the query duration. 

Frequent commits inside batch loops causing block cleanouts or reuse patterns. 

Retention is not garunteed and space pressure forces reuse. 

## Identify ORA-01555 history:

Select begin_time, end_time, undoblks, txncount, maxquerylen, maxqueryid, tuned_undoretention, ssolderrcnt, nospaceerrcnt, unxpstealcnt, unxpstealcnt, expstealcnt from v$undostat where ssolderrcnt > 0 order by begin_time desc;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c45e0b8f-afb6-4682-94a1-df5510735aa5" />

### Find the longest query recorded:

Select begin_time, end_time, maxquerylen, tuned_undoretention from v$undostat order by maxquerylen desc;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fe69b34e-0e58-4aa1-b860-a4c57321f260" />

### Retrieve sql text:

select sql_id, sql_fulltext from v$sql where sql_id='&MAXQUERYID';

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ff74cc63-f0b4-4bd0-825a-93f0a66cd2e4" />


### Alert Log search:

adrci
show homes
set home diag/rdbms/prod/prod
show alert -p "message_text like '%ORA-01555%'" -term
exit

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4493cd79-24fd-416c-954f-34d2f849f405" />

## Simulate this error in lap:

### Step 1: Create a small undo tablespace.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/68c224b5-6db5-4b9b-b824-5245cdee964f" />

### Step 2: Then tried to do some big transcation with no commit with an undotbs datafile of 5 MB. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ec4d72d6-c156-4529-b969-e4213ab34a1c" />

Tried with another small undo tablespace datafile of 1 MB with no autoextend, same result. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bec5314b-6b16-4de3-9d5d-3cf13938ba60" />


## Corrective Action:

Increase undo tablespoon size. 

Increase undo retention based on maximum query duration. **(?)**

Enable autoextend with a required maxsize. 

Tune the long running query.  **(?)**

Reduce unnecessary commit frequency in batch jobs. 

Schedule reporting away from heavy DML window. 

Use retention guarantee only when justified and sized appropriately. 

# Undo sizing:

## Undo generation rate:

Select begin_time, end_time, undoblks, txncount, maxquerylen, tuned_undoretention from v$undostat where begin_time >= sysdate-1 order by begin_time;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/112cacc2-821c-4d17-96f1-769e8468cb81" />

## Calculate Approximate Undo MB per 10 minutes:

Select u.begin_time, u.end_time, round(u.undoblks * to_number(p.value)/1024/1024, 2) as undo_mb from v$undostat u, v$parameter p where p.name = 'db_block_size' and begin_time >= sysdate-1 order by begin_time;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/963ebce0-2419-449a-a913-2979c9325ed9" />

## Estimate Required Undo size:

General sizing method:

Required Undo = Peak undo blocks per second * Required retention seconds * Database block size

Example query:

With u as (
Select Max(undoblks/600) as peak_undo_blocks_per_sec
From v$undostat where begin_time >= sysdate-7), 
p as (
Select to_number(value) as block_size from v$parameter where name='db_block_size')
Select round(
u.peak_undo_blocks_per_sec * &required_retention_seconds * p.block_size/1024/1024/1024, 2) as estimated_undo_gb from u cross join p;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7c1c9afa-f415-43d6-95d4-890945cc2788" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/174cedf5-d06a-40f9-8239-f9439b6ac3c4" />

**Please explain this query and this output ?**

## Compare maximum query length to retention:

Select max(maxquerylen) as maximum_query_seconds, max(tuned_undoretention) as maximum_undo_retention from v$undostat where begin_time >= sysdate-7;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/30858d03-3f2a-4626-a70b-86394829bc52" />


# Create and switch undo tablespace lab:

### Step 1: Create a new undo tablespece, start a transaction, don't commit and switch active tablespace;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/641c1b7a-569a-4e63-9ba0-3e43e9970633" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e5394894-1b27-48c0-8827-9f437cf00dae" />

### Step 2: Validate:

show parameter undo_tablespace;
select tablespace_name, status, contents, retention from dba_tablespaces where contents = 'UNDO';
select segment_name, tablespace_name, status from dba_rollback_segs where tablespace_name in ('UNDOTBS4', 'UNDOTBS5') order by tablespace_name, segment_name;


***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8d0facc0-ff89-444f-a90c-428ccccb206a" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/486ce160-bcc4-42f5-b32a-a5e597108c45" />

***

Do with previous and new one. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9ea700ee-d015-4d1a-8388-c6b7eddaa94d" />

### Step 4: Check transaction using old undo. 

select s.sid, s.serial#, s.username, r.name as rollback_segment, t.start_time, t.used_ublk, t.used_urec from v$transaction t inner join v$session s on s.taddr = t.addr inner join v$rollname r on r.usn=t.xidusn order by t.used_ublk desc;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9f31d41f-c500-4038-99c2-48bf80978f56" />

### Step 5: Drop old undo only after it is safe. 

select segment_name, status from dba_rollback_segs where tablespace_name = 'UNDOTBS4' order by segment_name;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6a22bb76-37a2-484e-a8a9-69e4f85855d5" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/04df221c-43ae-4058-b08a-e634fe9bdf6d" />

# Active transaction monitoring:

## Top undo consumers:

select s.sid, s.serial#, s.username, s.program, s.module, s.sql_id, t.start_time, t.used_ublk, t.used_urec, round(t.used_ublk * p.value/1024/1024, 2) as undo_mb from v$transaction t inner join v$session s on s.taddr = t.addr cross join ( select to_number(value) value from v$parameter where name = 'db_block_size') p order by t.used_ublk desc;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1c5e441d-64c0-4ff4-960f-8c8d836365f1" />

***
With an active transaction:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b661bca8-ba54-4770-b907-f460f071b8b7" />


## Transaction Age:

select s.sid, s.serial#, s.username, round((sysdate-to_date(t.start_time, 'MM/DD/YY HH24:MI:SS'))*24*60,2) as age_minutes, t.used_ublk, t.used_urec from v$transaction t inner join v$session s on s.taddr = t.addr order by age_minutes desc;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/49d94e87-3628-4d5b-8e0e-3137bb8a734f" />

***

with an active transaction:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1023b43a-2ecf-48ad-8550-76d0ae51fc11" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0bee38e5-3af9-4e38-90d4-3dfe14072a91" />


## Session sql:

Select s.sid, s.serial#, s.sql_id, q.sql_text from v$session s left outer join v$sql q on q.sql_id = s.sql_id where s.taddr is not null; 
**(?)**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/beab4b56-2cc4-48e9-a043-7a2a09e5b983" />

# Flashback and undo dependency:

Flashback is as its sounds, a Flashback or any image of what it was before. There is a way to display the previous data of a table which has been changed provided that data is still in undo records. For that it needs to be inside the retention period. But still it can be deleted before the retention period ends due to not having retention guarantee and space constraints in undo tablespace. 

## Flashback query:

Select * from undo_lab as of timestamp (systimestamp - interval '5' minute) where id = 100;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e85b989b-211a-4618-b98f-d035aa945770" />

## Versions query:

Select versions_starttime, versions_endtime, versions_operation, id, value, amount from undo_lab versions between timestamp (systimestamp - interval '8' minute) and systimestamp where id=100;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9ae9655c-6f1a-47bc-9445-942842ba4dfd" />

## Limitation:

Flashback depends on undo tablespace storage being available and is not a replacement of physical and logical backup or Flashback database. **(?) Maybe a database specially for holding flashback information. Need more details**

# Production safe undo checklist:

## Before change;

* Check database name, role **(?)**, host **(?)**, instance **(?)** and active undo tablespace.

* Review undostat for at least 7 days including peak load. 

* Check maximum query duration, tuned_retention, ORA-01555 count and no space error. 

* Check active transaction and active undo consumers. 

* Check filesystem/ Automatic storage management (ASM) and autoextend limits. 

* Confirm backup, data gaurd impac

t and rollback plan. 

* Do not drop old undo until now transaction references it. 

## Pre change scripts:

Select name, open_mode, database_role from v$database;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7b972bf4-c15c-4002-8bfa-bdf1c4b962e9" />

show parameter undo_management;
Show parameter undo_tablespace;
show parameter undo_retention;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5175b7d8-3e14-46cf-90bd-fc4e24dd946f" />

Select tablespace_name, status, retention from dba_tablespaces where contents = 'UNDO';

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3fdc6372-4533-4b59-88ba-1b5ed512eab3" />

Select file_name, bytes/1024/1024 as size_mb, autoextensible, maxbytes/1024/1024 as max_mb from dba_data_files where tablespace_name = (select upper(value) from v$parameter where name = 'undo_tablespace');

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8c3bf17a-7752-4f80-9c42-382c12ca1a8d" />

Select count(*) as active_transactions from v$transaction;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3ea400bc-fd46-4f51-90c7-aabd761481ed" />

## Post change validation:

Show parameter undo_tablespace;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e33ff9d3-9993-488f-bf0a-02682cebcc76" />


***

Select tablespace_name, status, retention from dba_tablespaces where contents = 'UNDO';

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/31ff00d9-fe46-41ad-8ef9-5f2509397be6" />

***

Select segment_name, tablespace_name, status from dba_rollback_segs order by tablespace_name, segment_name;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/255052e9-7508-4518-a8a6-55935f6da267" />

***

Select begin_time, tuned_undoretention, ssolderrcnt, nospaceerrcnt from v$undostat order by begin_time desc fetch first 12 rows only;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/06d1d230-ae52-48fc-83bd-025d621615d4" />

