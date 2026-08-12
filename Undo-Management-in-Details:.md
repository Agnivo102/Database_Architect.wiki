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

### v$undostat: 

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
