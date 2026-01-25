# Oracle base vs Oracle home

## Oracle home is the location where the Oracle application is installed. We can have multiple Oracle home location in one server. 

## Oracle base is used for storing the binary files of the database. We can have multiple Oracle base location in one server. But the standard practice of oracle is to keep one oracle

### ORACLE BASE:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3f878934-9f58-4905-9461-4bb2ae25ecc7" />


**One oracle base location can have multiple Oracle home location.** 


**echo "$ORACLE_HOME";**<br>
**echo "$ORACLE_SID";**

### If we have pfile not spfile.

### Do a mv spfileprod.ora spdileprod.ora_2026-01-24

### After that if we write show spfile in SQL prompt we can see that as the database has already started with spfile. 

### We can't create it as the database has already started with spfile. 

### Now of shutdown the database and start it again the we will see null as the spfile. It means my database has started with pfile not spfile. 

### The database would need at least either spfile or pfile to run. 

### Create spfile from pfile;

### If both spfile and pfile got deleted then we can create them from the memory as they exist in the database memory when it got started. 

### Create spfile from memory;

## Process of starting up database:-

### 1. Startup no mount:- In this state server reads the parameter file (by default it reads spfile, if it's not present then it will read pfile) and create the blank structure of System global area in memory. Parameter file has all the sizes of different parts of system global area. From there it creates them in memory.  It starts all the background processes. 

### 2. Startup mount: alter database mount: reads control file. Parameter has their path. From there it will read the control files. If the multiple control files has different contents then the database will also not start. From there the server learns that what data files are present in database as the control files has the metadata of the data files. 


### 3. Open state:- In open state server reads the data files. If any data file is missing physically which are written in control file then it will also not start. 
Shutdown immediate
PS -ef | grep prod

No output. 

Startup no mount 

PS -ef | grep prod

Many output. 

Dbwn there can be multiple the number states which number they are. 

Alter database mount;

Mount state server read control file..

Alter database open;

Open state

Startup command has these 3 process run together. 


Show parameter control_files;


2 types of vew;

Dynamic view :- Taking data from control file. So the database even in mount state can show the data. Any view starting with v$ is a dynamic view. 

Static view: Taking data from data file. So can only show the data when the database is in open state. Any view starting with dba_  is a static view. 

desc v$datafile

desc dba_data_file

Select name, open_mode from v$database;
Startup mount;
Alter database open;

Select table_name from dict;

Select table_name from dict where table_name like 'v$%';

Log files:

Select member from v$logfile;

User present in my database:

Select username from dba_users:

Desc v$parameter;  name, type, value (display these columns and see)

Select name, type , value from v$parameter;

Select name, type , value from v$parameter where lower(name) like 'process%'; show the process. 

The value of processes is 300. It means 300 users can be connected at one time to the database. 

Show parameter spfile;

Alter system set processes=400 scope=spfile;


Alter system set processes=400 scope=memory;

We always change the parameter at the demand of client. Some parameter change will not affect immediately. Some change required database restart. 




Select name, type, value, ISSYS_MODIFIABLE from v$parameter where lower(name) like 'process%';

There are 3 values for ISSYS_MODIFIABLE: 

False means the process needs restart of database to get the effect of changes. 

Immediate means the changes will be done immediately. 

Deferred means it will not require a database re-start just the session restart (log out and log in) to get in effect. 

If someone comes to me and asks for a process change. Then first check the processbto find whether it needs a database restart to go in effect. If it needs a restart go to management and asks for their permission first for a downtime. (the server will be shutdown then). If the permission is granted then only restart the database. 

Alter system set processes=400 scope=memory;

This change will only get affected after database restart.