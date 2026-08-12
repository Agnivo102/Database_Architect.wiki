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



# Baseline Health check:


 