# Restore and Recovery Flowchart:

<pre>

┌──────────────────────────────────────────────────────────────┐
│             Failure Detected (missing/corrupt data           │     
│                  file, capture error and file id             │     
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   
│             Access Scope Datafile/Tablespace/Database        │   
│                      Online or mounted recovery              │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   
│          Validate backups (list/preview/validate)            │ 
│                   confirm acrhive coverage                   │ 
└──────────────────────────────────────────────────────────────┘     
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│    Take file offline or mount DB (Protect consistency,       │
│                  stop access to damaged files                │
└──────────────────────────────────────────────────────────────┘  
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│                     Restore (Copy backup to datafile         │
│                     path file is physically replaced         │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│                     Recover (Apply incremental + redo        │
│                     Advanced file to current SCN             │  (?)
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│                     Consistency check (File checkpoint       │
│                         aligned, no missing redo             │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│          Online/Open Bring File online resume service        │ 
└──────────────────────────────────────────────────────────────┘ 
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│       Validate Application objects, sessions, alert log      │ 
└──────────────────────────────────────────────────────────────┘ 
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│     Document recovery Timeline, logs, result, prevention     │ 
└──────────────────────────────────────────────────────────────┘   
   

</pre>

# Test DataFile Complete Recovery Flow:

<pre>

┌──────────────────────────────────────────────────────────────┐
│          Indentify File (DBA_DATA_FILES / V$DATAFILE         │     
│                    Confrim Test Tablespace                   │     
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   
│                           Offline File                       │   
│                alter database datafile offline;              │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   
│                Simulate Loss (Move lab file only)            │ 
│                       preserve backup file                   │ 
└──────────────────────────────────────────────────────────────┘     
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│               Restore file RMAN Restore datafile             │
│                        copy from backup                      │
└──────────────────────────────────────────────────────────────┘  
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│              Recover file (Apply incrementals + archive      │
│                     Reach current checkpoint                 │  
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   
│                           Online File                        │   
│                alter database datafile online;               │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  
│   Validate qyery test table check alert log and file status  │ 
└──────────────────────────────────────────────────────────────┘ 
                                 

</pre>

# Core Recovery Concepts:

Restore: Copies a file from backup to a usable location. Returns a physical file but it maybe older than the current state of the database. 

Recover: Applies incremental backup, archived redo and online redo. Advances restored file to a consistent/current SCN. 

Complete recovery: Applies all required redo up to the latest available point. Normally opens without RESETLOGS. 

Incomplete recovery: Stops at a time, SCN, sequence, or restored point. Required OPEN RESETLOGS. 

Media recovery: Recovery from lost/corrupt physical database files. Uses backup plus redo. 

Instance recovery: Automatic recovery after abnormal shutdown. Uses online redo, no restore required. 

Crash recovery: Another term for automatic instance recovery. SMON/foreground procecces recover instance state. 

Datafile checkpoint: SCN recorded in datafile header. Must be advanced to match database consistency requirements. 


