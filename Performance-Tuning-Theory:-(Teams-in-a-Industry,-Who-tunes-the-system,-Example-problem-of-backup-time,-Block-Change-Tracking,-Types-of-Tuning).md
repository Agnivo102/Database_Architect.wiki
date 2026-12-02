# Teams in an Industry:

### Application Team: 
The ones who design, create, manage, maintain, tune the applications which connects to the database and is used by the business for their customers.

### Database Team:
The ones who design, create, manage, maintain, tune the database and is used by the business to hold data for their customers and their business.

### OS Team or System Administrator:
The ones who design, manage, maintain, configure, tune the OS itself on which the entire system run and is used by the business to host all their application and databases everything. 

### Storage Team or Storage Administrator:
The ones who design, create, manage, maintain, tune the storage devices which contains the business data, and these storage is used by the database.

### Network Team or Network Administrator:
The ones who design, create, manage, maintain, tune the network devices which connects the application, database and other components of the system with each other. 

### VM Team:
The ones who design, create, manage, maintain, tune the Virtual Machines, the type 1 hypervisors if its a on-premise server, which houses the applications and databases over the hardware on a server,

And some more. 

## Structure in each Team:

All Teams each have a solution architect who design their own component and direct the developers and administrators, developers who create the component and tune them, admins who manages the component etc. And over the solution architect over each teams there is a system architect who design the whole system and guides the solution architects of each team. 

# Who does Performance Team:

All these teams together tune a system. Performance Tuning is not just a Database Administration only thing, as I said before a production database doesn't exist in a vacuum, it has many application, many data pipelines and automated processes connected to it. So if there a performance issue it may not be related only to database, it can also be a connection issue between one application and database, or an application is creating deadlock many times etc. All these things will slow down the database, so to tune it, its a application team and database teams joint operation, similarly if its a OS configuration which is affecting the performance of the system then it will be DB Team + OS Team. It can also be joint operation of all the teams.

 
# An example problem:
We used to take an incremental level 1 backup and it used to take 1 hour to take. Now its taking 10 hours. 15 hours to take. Why? This is taking up unnecessary resources like CPU, RAM. An SQL which normally take 2 seconds to execute, now its taking 3 minutes. We need to correct this performance issue. How will you correct this problem?

Now the answer why its taking this huge time is because of Full Table Scan (FTS). Level 1 backup is taking the backup of the data blocks which changed since the last level 1 or if no level 1 is there, last level 0. 

LAST LEVEL 1 (1000 Blocks got backed up)<br>
After that 426 Blocks changed.

So how does the database engine will know which blocks changed?

The answer is Full Table Scan. Here's an example how will we do it:

## Real World Example of Full Table Scan:

<pre>
Yesterday BAG: 3 BANANA, 4 ORANGES, 1 APPLE
Today BAG    : 4 BANANA, 2 ORANGES, 3 APPLE
</pre>

See the earlier example, after yesterday the content of the bag changed. How will I know how the bag's contents changed today?

I need to check the bag fully and then compare today's contents with yesterday's contents. 

Similarly the database engine also need to check a table completely or do a Full Table Scan, then compare the current data blocks with the previous backup's data blocks to know what things are changed. Then those changes are only taken as a backup. 

## Full Table Scan during Backup on Database's perspective:

We know every Oracle data block has an SCN (System Change Number or a number generated at every nano second the database is running, and when commit happens it records that SCN to track which statements are commited) stamped in its header (and footer) whenever it is modified.
When you run an incremental Level 1 backup, RMAN reads every block in every datafile (sequentially, from block 1 to the end) and checks its SCN.
If the block's SCN is newer than the SCN of that data block in the previous backup, RMAN backs up that block.

## Why FTS Slows the performance:

This takes longer time because reading a 10TB of datafile, then bringing each blocks to RAM, then compare the SCN, all these just to take data block SCN captures all the Input/Output system and OS File Cache and competes with your normal SQL queries for disk I/O, CPU, and memory turning a 1-hour backup into a 10–15 hour slog and slowing a 2-second query to 3 minutes.

## Block Change Tracking:

If we turn on a parameter block change tracking to true which is false by default this will get faster. To understand this lets check a real world example:

## Block Change Tracking real world visualization:

Imagine a 10,000-page huge book. Yesterday you backed up all the pages you needed. Today, 426 pages were edited.

Without Block Change Tracking: You flip through all 10,000 pages checking the backup date at the top of every page. That takes hours and ties up the library.

With Block Change Tracking: There is a small index card in front of the book. Whenever a page is edited, someone jots down just the page number (e.g., Page 42, Page 1,890, Page 7,412) on that index card. Today, you looks at the index card, flips only to those 426 pages, copies them, and finishes fast.

## Block Change Tracking in Database:

This is what happens in the database. Block change tracking uses a small binary file known as the Block Change Tracking File to keep all the modified block addresses. 

### When a transaction modifies a block in memory and commits/writes changes out, with Block change tracking:
 
1. Redo log records what actual data is changed.
2. Block Change Tracking records where a block changed (File# + Block#), not the new data or every individual row edit.

So, when the incremental backup starts RMAN don't have to read the entire datafile to know what is changed, it just reads the Block Change Tracking File and goes to the specific Oracle Data block address which has changes and records the new block in the backup, so a Full Table Sacn is not required and it doesn't keep holding resources for an unnecessary amount of time. Also, the file which records the changed block addresses only has the address of the changed data block so it's really lightweight. 

## Enable Block Change Tracking:

To check the current status of Block Change Tracking run: SELECT status FROM v$block_change_tracking;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7a8cfb44-73c0-46fc-8655-6cb27437f9fd"/>

***

Its showing disabled as its disabled by default. To enable it:

ALTER SYSTEM SET DB_CREATE_FILE_DEST='+DATA';

This creates the Block change tracking file. This file has Database-wide scope. Even if your database has 50 or 500 datafiles across multiple tablespaces, all of their changed block tracking data goes into that single file. In a multitenant container database, BCT is enabled at the CDB level and uses one database-level tracking file covering the containers rather than a separate tracking file per datafile or PDB. s: In an Oracle Real Application Clusters setup, all database instances share that same single tracking file, so it must live on shared or clustered storage like in an ASM Disk. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d85831e7-81ca-45d9-8557-0a15480b603b"/>

***

ALTER DATABASE ENABLE BLOCK CHANGE TRACKING;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/117769da-ed3c-4371-9276-47cc6fe2577d"/>

***

This command creates the BCT file and starts the background process to track changes. The additional background process Change Tracking Writter does this.

SELECT status, filename FROM v$block_change_tracking;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f668232b-f747-4e33-8bfe-9a56df01d2f2"/>

***

We can also increase the parallelism by increasing CPU Channel to increase the speed of backup taking. This is how a performance tuning is done.

# What does a DBA Tune:

## Instance Tuning:

Instance tuning is the first type of tuning which Database Team does alone without any other team intervention is Instance Tuning. We have done this before. An example is that:

1. If there is any memory problem like FRA size which stops the transaction we increases its size.
2. If an user can't connect to the Database because the processes parameter's maximum value is reached, so we increase the value of the parameter to allow more connections.

All this changes, like we need to change any configuration of the database or change any parameter, etc all these things fall under Instance Tuning. 

## Application Tuning or SQL Tuning:

This type of tuning is a joint operation between Application Team and Database Team. See when there is any SQL written by a developer which is running for a long time, it is taking an unnecessary amount of resource, maybe the SQL was poorly written which is taking more resources in the database:

An example is using multiple group by in multiple sub-queries instead of using window function or conditional aggregation, the former one will cause multiple Full Table Scan, second one will only scan the table once to give same result, in the case the former one is a poorly written query. 

Application Tuning or SQL Tuning is just checking all these, then changing this if there are cases like this found. 

Now DBA will give the information that what SQL is creating problems and the Database and Application Team will jointly rectify this. AWR Report, ADDM Report all these can be used to find out these SQL.

## OS Tuning:

We require the OS Team, Storage Team and the Database Team all them, this is all of their joint operation. With all of them we do some tuning on I/O(Input Output), swap memory, OS parameters, throughput all these, we tune them to make the system work smoothly. DBA will give the info about the I/O and throughput to the storage and OS Team, and OS and storage team will work on together with DB Team to tune these things. 

All these tuning is a joint operation with the other teams even VM Teams too.

# How to Tune:

Now how we will tune?

## First step is basic diagnostic which is finding out what SQL or what creating the problems:

We can use these tools to do these basic diagnostics:

1. Dynamic Performance Views: This is nothing but the v$ views. We use them to see every detail on the database. So this can help in basic digonistics. Example: v$session, v$parameter, v$processes, v$sql etc, all these views, these are the 1st steps we check for this. 

2. Metrices: We know sysaux tablespace stores the snapshots of the database. All these snapshots are stored in front of metrices. These metrices are used to create all the reports like AWR, ADDM, ASH etc. 

3. Oracle Enterprise Manager (OEM) Tool: Remember the OEM Tool, the tool which shows everything every minute details in the database like which SQL is taking what I/O, CPU, RAM, what session is doing what, how many sessions, what each session is doing, what processes are taking what resources all every details are shown by OEM Tool in picture or visualization, the graphical representation of all the issues and happenings in the database, this tool is extremely useful as we humans understand picture much better than text and numbers. But again, Oracle Enterprise Manager is extremely expensive so very few industries has it. There also are similar tool like Grafana, SQL Developer, these tools are partially similar to OEM, these tools are open source and don't need huge cost but they are much limited than Oracle Enterprise Manager, like these tools doesn't every end to end detail like OEM does and their visual are also not great as OEM. But as OEM is very costly and very companies can only afford it, so these open source tools can also be used.

 