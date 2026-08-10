# Flowchart in Details:

<pre>

┌──────────────────────────────────────────────────────────────┐
│             RMAN CLIENT (connect to Traget DataBase          │     //The RMAN client we connect 
│                  or optionaly a recover catalog              │     to backup or restore database 
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   
│             RMAN CHANNEL (The channel which reads            │   //The server session to read or backup data    
│                       or writes data                         │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                     Connects to database files               │   //The source files, whose backup is taken
│     (Data files, Control files, Archived log files, SPfile)  │
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐   //Backup destination where backup is kept
│          Writes the backup in backup destination             │    (like /u01/backup/)
└──────────────────────────────────────────────────────────────┘     
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐ //Metadata like the timestamp of the backup taken, 
│    Repository update (Control file or recovery catalog)      │  location of the backup, is avalable or expired etc 
└──────────────────────────────────────────────────────────────┘  is written in control file or recovery catalog
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  //RMAN detarmines which backup is obsolete  
│                     Retention Evaluation                     │  according to recovery window and redundancy policy
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐ //Validation by crosscheck backup and v$rman_status
│                       Monitor and Crosscheck                 │  dynamic view and list backup to see is they are 
└──────────────────────────────────────────────────────────────┘  physically available or not. 
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐ //Restore Validate and validate database
│                    Test Restore Readiness                    │  to check ?
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  //restore database, recover database
│                          Recovery Use                        │    restore data from backup
└──────────────────────────────────────────────────────────────┘    
 

</pre>

# RMAN Repository Architecture:

RMAN repository or the repository of physical backup holds the metadata (data about data) information 
