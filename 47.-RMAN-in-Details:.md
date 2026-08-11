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
│                    Test Restore Readiness                    │  to check (?)
└──────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐  //restore database, recover database
│                          Recovery Use                        │    restore data from backup
└──────────────────────────────────────────────────────────────┘    
 

</pre>

# RMAN Repository Architecture:

RMAN repository or the repository of physical backup holds the metadata (data about data) information about the backup like when the backup was taken the exact time, the location of the backup etc. 

This repository can be 2 things:

## Control File:

We know control file is the repository of the physical backup and holds all metadata information about backup. 

## Recovery catalog:

This is another place which can be used as a repository for backup. This recovery catalog is a separate database schema, entirety dedicated for metadata about backup. This requires an extra database schema, their separate maintenance and backup. In return it keeps longer historical information about backups, centralized reporting, can be used to store scripts for backup, and will hold historical metadata even if the control file is lost. 


# Core Concepts:

### Target Database:

The database that is being backed up or recovered.

Example Command: rman target /

### Recovery Catalog:

External database schema for metedata regarding backup. This is optional.

Example Command: rman catalog rman@RCAT

### Channel:

The server session which does the backup and read and write operation on the storage. 

Example Command: device type disk **(?)**

### Backup piece:

Physical file produced by backup

Example Command: backup datafile 1; 
Sample file: db_1.bkp

### Backup set:

Logical RMAN backup containing one or more backup piece.

Example Command: backup database;

### Image copy: 

Copy of a datafile, control file or archived log **(?)**

Example Command: backup as copy database;

### Tag:

A level assigned to the backup file.

Example Command: backup datafile 1 tag 'Name'; OR backup incremental level 1 database tag 'Level_1_differential';
 
### Checkpoint SCN:

System change number, a number generated every nano second the database is active, used in many things, like to put the SCN of the commited DML sentence in control file and the header of data file to know which statements are commited. Here RMAN uses this for incomplete recovery and complete recovery **(?)** .

### Obsolete:

No longer required by configured retention policy. 


### Expired:

Recorded in repository but the physical file got lost. Need crosscheck backup; to find them.

### Avaiable:

Physcal backup file exist now and its record exist in repository. 


# Backup Types and Format:

## Backup Set:

### Feature                   

**Storage Format:** RMAN propritory backup pieces.

**Compression:** Supports RMAN compression.

**Unused Block Skipping: (?)** Supported

**Restore required:** Yes.

**Typical Use:** Standard Backup Strategy.


## Image Copy:

### Feature

**Storage Format:** Exact copy of source file.

**Compression:** Normally same size as source.

**Unused Block Skipping: (?)** Not applicable in the same way.

**Restore required:** Can switch directly to copies.

**Typical Use:** Incrementally updated copy or fast switch over recovery **?**.

**Command:** Backup as copy database.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cc6e0fcd-77bf-4f8d-9bf9-77f556c1c958" />

***


## Types:

### Compressed Backup set:  Database backup in compressed state.

backup as compressed backupset database;

### Archived log backup:

backup archivelog all;

# Channel:

The session through whch backup input and output operations are done.

## Set up Automatic Channel:

configure device type disk parallelism 3 backup type backupset;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/61825c22-8a1d-4f80-a20d-e0700e40cb3d" />

***

## Set up Manual channel:

<pre>

run
{
allocate channel c1 device type disk;
backup database;
release channel c1;
}

</pre>

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/083c21a4-3d41-4b62-914b-4eed164e4c1f" />

***

## Set up Multiple Manual channel:

<pre>
run
{
allocate channel c1 device type disk;
allocate channel c3 device type disk;
allocate channel c3 device type disk;

backup database;

release channel c1;
release channel c2;
release channel c3;
}

</pre>

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/38004301-7889-4970-8904-1b8c62e9aef9" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/60b40d54-149f-4ea8-964a-cbd85200ac83" />

***

# Channel Format:

configure channel device type disk format '/u05/rman/%d_%T_%U_%s_%p_%t_%c.bkp';
<pre>
These are format variables. Their use is optional and can be used as you want.

%d : Variable for Database Name.

&T : Variable for date in YYYYMMDD Format

%U : Garunteed unique backup piece name

%s : Backup set number

%p : Backup piece number within set

%t : Backup set timestamp

%c : Copy number

</pre>

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8bec8c67-b574-4823-b60f-0efff8d2e9ca" />

***

The location of the backup changed. 

# Retention and Deletion Policies:

Retention policy is the settings RMAN keeps backup files of the database. It **(?)** 

## Recovery Window:

**configure retention policy to recovery window of 10 days;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2ec84b86-b0e1-4075-bdec-afbc94c6b83d" />

***

RMAN retains enough backups to recover the database to any point within the last 10 days **(?)**

## Redundancy:

**configure retention policy to redundancy 2;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/65e3f5ce-95c9-4dbc-8771-d4740505d044" />

***

RMAN retains 2 complete backup generation. **(?)**

## Disable retention policy:

**configure retention policy to none;**

***
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e6ead6d8-ab7e-486a-a1b7-69dac979605e" />

***

## Report obsolete:

which one to report obsolete? **(?)**

**report obsolete;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ba395bb3-347e-4187-b410-e53a45137d13" />

***

## Archived Log Deletion policy:

**configure archivelog deletion policy to backed up 1 times to disk;**

**This means that after that arhive log is backed up 1 time in a backup file, the archive log will be deleted.(?)**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c87f1cd5-97f4-4c1a-99ee-549886a431c7" />

***

## Data Gaurd deletion policy example: ?

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4d5e8cc4-9de3-4a43-adba-e0fd4e88575e" />


# Associated Views and Commands:

### v$rman_status:

RMAN Operation status and timing

### v$rman_output:

Recent RMAN output in memory.

### v$rman_backup_job_details:

Backup job duration, size, throughput, status.

### v$backup_set:

Backup set metadata.

### v$backup_piece:

Backup piece metadata.

### v$backup_datafile:

Datafile backup records.

### v$backup_redolog:

Archive log backup records.

### v$controlfile_record_section:

Control file record usage and capacity.

### v$recovery_file_dest:

Fast Recovery Area (FRA) Size and usage

### v$recovery_area_usage:

FRA usage by file type.

### report:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/298ad0d0-7704-491a-acb4-c3315c406e32" />

### crosscheck:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/035a2532-5167-457f-be12-dc1a96667e23" />

# RMAN Connection:

### Normal OS Authentication:

rman target /

### Connect using net services:

rman target sys@PROD

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6447045f-8e85-4f6b-94da-7de7d52111ed" />

***

### Connect with recovery catalog:

**How to create a catalog database?**

rman target / catalog rman_catalog@RCAT

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ee325908-7f62-4ec8-9fe5-c2910f7de0ef" />

***

### Inside RMAN:

Connect target /

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/53ace92d-b638-4907-9c51-bb617a7e9c54" />

***

### Validate Target:

sql 'select name, open_mode, log_mode from v$database';

**(?)**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cfaa8942-0b7c-48ad-ad91-edd07837f2c8" />

***


# Display configuration:

A configuration is the set of setting for all the features of a tool. 

### show all:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/710ebe10-7409-414d-bb63-437af56d83ab" />

### Show retention policy;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cee84341-47d5-4909-a1c8-ad7258a41945" />

### show controlfile autobackup; ?

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c1ec187c-3d27-4180-be96-577524809c50" />

### show device type; (what else can be the device types?)

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4c8f9d01-d6b3-44d4-b009-6070641cad45" />


### show default device type; (why these 2 are separate?)

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f81e9db9-91f5-40d7-acbc-fcf5ae2101bc" />

### show channel; 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/027ad478-49cb-4610-a247-c606e7304483" />

This is what I set.

### show compression algorithm; ?

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/aeaa61b7-3d92-4dc8-b40f-244faf0e8b26" />


### show encryption for database; ?

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2a2ab05e-0410-47fb-8a27-740b8b2b6f3c" />


### show archivelog deletion policy;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1b50a038-da95-4eb5-8b23-a5a4fc4c80f6" />


### show snapshot controlfile name; ?

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/db34bdb1-e3f1-449a-ad8b-fa50570a96ad" />


## Capture configuration to log:

### rman target / log=/u01/backup/log_rman_$(date +%Y%m%d_%H%M%S).log append

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6eae4f3f-3789-40cc-9467-bc4ec756b7b8" />


# Setting up the RMAN Tool for a Standalone Lap Database:

### Requirement: Comfigure a 14 day recovery window, disk backup destination, 2 channels, compressed backup set, control file autobackup, archive log deletion after one successfull disk backup.

Step 1: To see the current configuration: show all

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b670002e-f3bd-4deb-88b3-8c37be4efb92" />

***


Step 2: For 14 days recovery window: configure retention policy to recovery window of 14 days;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8c3ea8e3-70c5-4e71-a6c5-9dd4c22f8529" />

***

Step 3: 2 channels, disk backup destination, and compressed backup set: configure device type disk parallelism 2 backup type to compressed backupset;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/52f407d1-f570-47e2-95ea-4274c90661df" />

***

Step 4: Control file autobackup: configure controlfile autobackup on;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de125ca9-0165-4088-83f1-7d0997978dc8" />

***

Step 5: Archive log deletion policy to delete after one succesful disk backup: configure archivelog deletion policy to backed up 1 times to disk;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f3a15b7d-979c-47a1-8dce-3898dfc01189" />

***

Step 6: Validate: show all;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2aed3331-2d0f-46b7-8fa7-fa256704a48c" />

***

Previously the backup optimization **(?)** was turned off so i turned it on. And see the highlighted ones, it matches with the requirement. 

# Some Backup command;

### Control file: backup current controlfile;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/388ff83e-7ba7-40b9-b5d7-435a03ea7943" />


### Spfile: backup spfile;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a7c368cb-fac6-4b5e-a786-75e57b92b328" />


### Archived log from specific time: backup archivelog from time "sysdata-1";

**sysdate - 1 (?)**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b83879b4-24e5-4294-94e2-a3f9e83b95b8" />

***


### Backup with tag and specific format and location: backup database tag 'tags' format = '/home/oracle/%d_%T_%U.bkp';

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/28a0cbb2-47d8-4f26-a209-7004da8200c8" />


# Monitor RMAN Jobs:

**select session_key, input_type, status, start_time, end_time, elapsed_seconds, input_bytes_display, output_bytes_display, output_device_type, compression_ratio from v$rman_backup_job_details order by start_time desc fetch first 30 rows only;**


***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7ff0cc1f-c17e-48a7-97ae-548b9b336766" />

***

**select session_recid, session_stamp, operation, status, start_time, end_time, object_type, output_bytes from v$rman_status where start_time > sysdate - 7 order by start_time desc;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/61db3b59-f9c4-461c-a880-b8a16e66a3c0" />

***

**select recid, stamp, output from v$rman_output order by recid;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8cf42bb9-0629-4b67-8309-8e9a4d148d89" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/313c76d3-d54f-4427-bbeb-3f0e6c3cd380" />

***

**select sid, serial#, opname, sofar, totalwork, units, round(sofar * 100/nullif(totalwork,0),2) as pct_done, elapsed_seconds, time_remaining from v$session_longops where opname like 'RMAN%' and totalwork > 0 and sofar = totalwork order by start_time;**


***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c6eb2c4a-87cd-45f4-b648-d7ca70bd94cf" />

***

**select handle, status, device_type, bytes/1024/1024 as size_mb, start_time, completion_time, compressed from v$backup_piece order by completion_time desc fetch first 50 rows only;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cab3198a-dccf-4348-953a-7bca6168f965" />

***

# Some backup commands:


## List Backup Commands:

**List backup;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5275cc46-44e5-4109-8771-163ba6ab950c" />

***


**List backup summary;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c9e61f20-7626-48fa-92a6-5b9c8e7c2c4c" />

***

**list backup of database;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/436ef2d9-9268-4570-9a2f-632ceb7bfd12" />

***

**list backup of archivelog all;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5c41ced0-fc00-4ec0-9e08-1a0968e2a4f0" />

***

**list copy;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/70733b54-9bd0-47b1-9f4a-e7122911094c" />

***

**list expired backup;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ed807039-9b10-4a37-ac32-9e3bc9eea344" />

***


## Crosscheck Commands:

**crosscheck archivelog all;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cedc04a3-615f-4d9e-85e9-e04349e916c0" />

***

**crosscheck copy;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/109a336d-36d8-4156-8df9-394f0b2bb401" />

***

**crosscheck backup;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/23562426-faa4-47b2-8411-87f7b6cfbbd9" />

***


## catalog existing backup piece:

**Catalog backuppiece 'name and location to the backup file';**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/81809c1e-ed2a-4456-86bd-f7093a366186" />

***


## Create a logical directory and record it in the repository:

This is similar to create directory for expdp and impdp.

Catalog start with '/u05/rman/';

Or

Catalog start with '/u05/rman/' noprompt;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2ab7dd19-81ad-4c46-ab72-182cb4830f88" />

***

No prompt is for not prompt the user to enter yes or no. 

## Delete expired backup:

Delete expired backup;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/392a042f-5962-4f4e-930e-7e5fe88fc605" />

***

Delete expired archivelog all;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5de9e51d-cec5-4561-9d09-b5f1572ba97f" />

***

## Uncatalog without deleting the file:

Change backuppiece 'the name and path of the catalogged file' uncatalog;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fa4bccf5-8e0d-468a-ac9b-3f60de391438" />

***

# Validation and restore Readiness:

## Validate database blocks: ?

Validate database;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/702c244d-b194-446d-b2af-651ca8718de2" />

***

## Validate database with logical checks: ?

Backup validate check logical database;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7eb4598e-0682-4f16-aaef-5d1d508f1e99" />

***

## Restore validate:

Restore database validate;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/863cd17f-a538-4e07-984c-920490b1d4ac" />

***

## Validate control file: ?

Restore controlfile validate;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/71ffb436-ffdd-4ccf-a4eb-a0c80352ae94" />

***

## Validate spfile: ?

Restore spfile validate:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b115f9e3-0a17-4806-a6b1-c9e403e2f36f" />

***

## Preview Restore: ?

Restore database preview;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/25b37a08-ca84-48bd-8d35-ccd8b4b4a31a" />

***

## Preview Restore summary: ?

Restore database preview summary;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/956548cd-a829-46b6-88b4-46640967534c" />

***

## Corruption view: ?

Select file#, block#, blocks, corruption_change#, corruption_type from v$database_block_corruption order by file#, block#;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fe03ceb3-a551-40c1-bde7-bb5d62f20bdb" />

***

# Control File and spfile protection:

### Enable autobackup:

Configure controlfile autobackup on;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de125ca9-0165-4088-83f1-7d0997978dc8" />

***


### Do an manual control file backup:

Backup current controlfile;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/388ff83e-7ba7-40b9-b5d7-435a03ea7943" />

***

### Manual spfile backup:

Backup spfile;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a7c368cb-fac6-4b5e-a786-75e57b92b328" />

***

### List control file backups:

List backup of controlfile:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d07683a6-3d84-4f2b-9910-5b5e49ad35b3" />

***

### List spfile backups:

List backup of spfile;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2c96dd56-5695-49cf-914b-0f8d1c6e6222" />

***

### Control file record usage:

Select type, record_size, records_total, records_used, first_index, last_index, last_recid from v$controlfile_record_section where type like 'BACKUP%' or type like 'ARCHIVED%' ordered by type;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f408342e-ab48-4a98-827f-a5ea93c63e04" />

***

### Record keep time:

Show parameter control_file_record_keep_time;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/319abceb-4bd9-413a-9c87-2ac1f15eb285" />

***


# Common Error and Troubleshooting:

### RMAN-06171: Not connected to target database

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/dd27be64-3641-4651-b92b-52dbb44178db" />

### ORA-19504/ORA-27040: Cannot create backup file

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/dc02837c-5b38-4827-abd1-36b636c010a3" />

### RMAN-06059: Expected Archived Log Not found

### RMAN-06023: No backup or Copy Found to Restore

### Backup is Slow:

select input_type, status, elapsed_seconds, input_bytes_per_sec_display, output_bytes_per_sec_display, compression_ratio from v$rman_backup_job_details order by start_time desc fetch first 20 rows only;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6afcb894-4bc7-4825-a38e-7ab8febf46ed" />

***

# Production-Safe RMAN Checklist:

## Before Configuration Changes:

**1. Capture show all output.**

**2. Confirm database role, archivelog mode, fast recovery area, data gaurd status.**

**3. Review RPO, RTO, retention, archive deletion and offsite requirement. ?**

**4. Validate backup destintion capacity and throughput. ?**

**5. Confirm control file autobackup and SPFILE protection.**

**6. Plan rollback commands for every configure statement. ?**

**7. Test restore and recovery regularly. ?**

## SQL Check:

**select name, open_mode, log_mode, database_role, force_logging from v$database;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bc045040-fcfa-4d20-a793-84447966a333" />

***

**select name, space_limit/1024/1024/1024 as limit_gb, space_used/1024/1024/1024 as used_gb, space_reclaimable/1024/1024/1024 as reclaimable_gb from v$recovery_file_dest;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1d3f4306-eece-49ab-9a95-6a62ea10b76b" />

***

**select file_type, percent_space_used, percent_space_reclaimable, number_of_files from v$recovery_area_usage order by file_type;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4559c71e-2deb-478e-afbf-f8ad69489368" />

***

### Pre-backup summary:

<pre>
show all;
crosscheck backup;
crosscheck archivelog all;
list backup summary,
report obsolete;
</pre>

### Post backup validation:

<pre>
list backup summary;
list backup of database;
list backup of archivelog all;
restore database preview summary;
report need backup recovery window of 14 days;
</pre>