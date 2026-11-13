# Clusterware resources and Local Resources:

We know that ASM is a clusterware resources, it means there are multiple background process running to initiate the ASM and multiple databases can use a single ASM Instance and Disk Group. To check the services of all the configuration that has happened till date. Use this command:

## Check the status for the resources with ASM:

crsctl stat res -t OR crsctl status resource -t

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8aae8938-9dfb-4c8a-867e-e25d2ffac03c" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/53770d99-dd02-45bc-b8a8-fd191b638c3d" />

***

Now the first one has the local resources and the second one is the cluster resources. 

## Local Resources and Cluster Resources:

Local resources has information related to many things. First and Second one is our Disk groups we have, the status is online it means it is mounted (we can see this disk group details from asmcmd). The second one is Listener and it is also shown online, The third one is the ASM Instance.

Inside cluster resources the last one is my database, my server currently has only one database, so one is showing, if multiple Database were configured over ASM, we could have seen all from here, The status of the DB is showing online that means it is running, the name of the server host1, state is open and it is also showing the home location. We can see all this information from this single command, by the way this is only available for ASM and databases configiured over ASM. The entries in the down like cssd, diskmon, evmd we have seen this here:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6773551f-75e6-4466-b9e5-8d408659c34f" />

See we can see cssd and evmd here, all these are daemon process, all these processes belong to High Availability Services and is for Oracle Real Application Cluster(RAC). 

## Way to startup and shutdown database configured on top of ASM:

Now to stop a database configured on top of ASM to shutdown never use shutdown or any of its options. Use the command: 

srvctl config database (//We can see the currently present databases in current server)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/569a85e4-8201-438b-8464-82043bc281bf" />

***

srvctl config database -d prod (//We can see the details of the database name we give)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5731e1de-d419-4c95-a082-9c762fb8c26e" />

***

See all this details about prod database like its home location, instance name, parameters, location of spfile, role of the databases, disk groups it is taking. 

srvctl stop database -d prod

For some reason the prod database showed this error. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bba6cf41-7b36-48bd-aec1-5d90b669d728" />

***

Lets try it with this database.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/12e55da0-0a59-4495-b7e4-69a4d5f35cee" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/410b52f9-41e4-4e1e-b5ae-bdb148e5d212" />

***

See this worked. Always use srvctl stop database -d DBNAME to stop a database that is configured on top of ASM. crsctl command is a comman to stop, start and check the resources of ASM, crsctl is for checking the entire cluster resources (in simple words this means group resources, where multiple groups or systems are interconnected with each other and acting as a single system), and ASM is a clusterware resources, remember multiple databases from different server can connect to and use a single ASM Instance and single ASM Disk. 

With normal shutdown some of the processes wont shutdown, and they will up an running, remember inside the ASM instance if we use the shutdown the High Availability services processes won't stop, and we need to use crsctl stop has to properly stop all of them, this is for the same reason, oracle highly recomends to use srvctl stop database -d DBName and srvctl start database -d DBName for shutdown and starting up Databases configured on top of ASM.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/91408188-d34d-4ef5-a60e-f9b57d6b109a" />

***

These srvctl and crsctl are all part of the Oracle High Availability service, this OHAS's purpose is if the server is shutdown or restarts all the services for ASM will bed started automatically on boot. Database configured on top ASM can start autonmatically with High Availavility services depending on its configuration. Check here on the output of srvctl config database -d dev:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9799f6f1-99a0-4da9-9648-3138b29be151" />

***

See if the management policy is automatic it will AutoStart with OHAS and ASM when server restarts. If its manual then it will not autostart and we need to do it manually. 

Now if srvctl is taking too much time to shutdown use shutdown immediate to shutdown the database, and if it is taking too much time then use shutdown abort to shutdown the database, yes shutdown abort which will not even fire the Force Checkpoint during shutdown, if there is no other way like if resources is occupied with some other transactions or there is some lock, then shutdown immediate may take time and it may increase to 1 hour or 2 hour. Don't wait for that long, maximum we can wait upto 20 minute. Then try shutdown abort. We can do that. But one important thing, if we did shutdown abort then use startup command to manually start the database instead of srvctl. 

### Important Note about shutdown abort:

Lets clear one misconception about shutdown abort. We know this shutdown doesnt fire the force checkpoint which causes the control file, data file and log files to be not in sync during shutdown, but this doesn't break the database. During the next startup SMON will automatically recover the instance, because the thing that force checkpoint does i,e checkpoint information (Checkpoint SCN, checkpoint time, Redo log thread information, Redo log sequence information, Control-file checkpoint record, Datafile-header checkpoint record) all these information are alredy in the redo logs and archived log files. SMON sees the archived logs and will do the instance recovery (this process is mostly same as recover database we do during RMAN Backup where they check the archived logs and apply those changes in the datafiles and control files) automatically. So shutdown abort can be used if necessary as this will not break the database. 

If shutdown abort also taking a lot of time due to some reason (like imagine the RAM is blocked and no empty space is remaining, in that scenario we need to forcefully shutdown right?, this is the same in database) then we need to kill the database process from OS Level. Like use ps -ef

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9a310df3-74f4-4b81-8064-876fdbf8ed0c" />

Then kill -9 PID, we need to kill the database processes from OS Level. 

### When to use abort or OS Level process kill:

See like in said before doing any production database shutdown always take permission from customer, but in scenarios where you are doing any patching activities, there is a total of 3 hours downtime, but we are seeing shutdown immediate is taking 1 hour of time, and for our patching we need a minimum of 3 hours, so if we wait for 1 hour then database downtime will increase to 1 more hour time from what they gave permission. In that scenario we have to use any way like first shutdown abort and if it doesnt work then from the OS Level to shutdown the database, DBA have the authority to do that. 

# Views to be used in ASM Instance:

### v$asm_disks:

select name, path, header_status, mode_status, state, total_mb, free_mb from v$asm_disk;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3eb82566-b814-44da-b232-5d9084b21986" />

The header status tells that whether the disk is a member of a disk group or not, it means whether it already configured by ASM Filesystem and is added under a disk group or not, if we had a disk which has currently the label for ASM but is still not configured by the ASM Filesystem and is not attached to any disk group then it would have showed provisioned. 

# To Disable and Enable Oracle High Availability Services:

As we said OHAS's purpose is if the server is shutdown or restarts all the services for ASM will bed started automatically on boot. If we want to disable this, and make it so that it will only start when we say then run crsctl disable has

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8e4deef9-575d-462a-856e-470e0bcad91e" />

***

Now if the server restarts the High avaiability services and ASM will not start automatically. We can manually start and stop it, 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ad951582-f266-463f-8e4a-53f0a7ed06b8" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8948fc0b-6fa1-4472-b382-1fd550eb5caf" />

***

But to re-enable the autostart use crsctl enable has

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de5f36cc-476d-45ee-b899-a83fd68a97f5" />

***

Now the autostart is enabled again. 

# Move Datafile from Filsystem to ASM:

Imagine somewhat made a mistake and forget to add + sign before the disk group name, this is a human error and this can happen. This would let to a data file being created inside the OS Filesystem, and this can drain the space needs for the OS to run. So if that happens we need to move this data file as it is as there can be important data inside, to the ASM Disk. 

alter database move datafile '/u01/app/oracle/product/19/dbhome_1/dbs/DATA' to '+DATA';

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/80956edf-767e-4656-a9db-53902a47db06" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/88967dce-4a46-48c8-8166-3a9483945c06" />

***

See it got moved to the ASM Disk from OS Filesystem. We never need to or should rm to delete a datafile, as see when we create a datafile, that info got stored in control file, so if we delete datafile with rm then it will not even mount the DB as it will expect the dbs location to have a file, and its not present here. In that situation we have corrupted our database and we need to restore the datafile from backup to open the database. Using move, that location change is also updated on the control file.

Also see in the OS level where we created the DATA file in dbs location, the owner is showing oracle asmadmin instead of oracle oinstall. This is due t fact that the tablespace is in the ASM, and we created a file belonging to it in the filesystem, to manage this has to be integrated with ASM, for that integration oracle user's secondary user group asmadmin, this asmadmin user groups manages the integration of the database with ASM, so that oracle engine can integrate that the tablespace is in ASM disk and one of its files is here on OS Filesystem dbs location, so that later we can move to the ASM, this integration is required, for that asmadmin user group is used instead of oinstall group. 

# ASM Disk group details:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/387849c1-435a-4725-88a0-f388bc574cab" />

***

We can recognise lsdg. But we can also recognize cd DATA/ and ls -l right. These are standard Linux commands we know. ASCMD has these basic Linux commands to use, we we can use cd to to inside a disk group and see its contents. A disk group is a logical entity, similar to a directory, its contents are physical disks and files, also disk are also files to Linux. 

Inside ASM sub-directory it has ASM Details, inside DEV it has dev Database files, and the last is a password file for ASM.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de70b0dc-938a-4b6d-b317-4ac05a792526" />

***

See all these details are similar to how OS Filesystem recognize and organize files.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3530f39c-64be-4995-ae0e-3d0f6eb6bc0a" />

# Dismount and mount a ASM Disk:

Now what if we unmount this DATA Disk group while the database is running. Remember the database is actively using this disk group. So we can do that, but the the running tranaction data will have no where to go causing error. SO only unmount disk group which is used by a database only after shutting down the database and firing the force checkpoint and save our data in the physical disk properly.

Lets try to unmount the FRA disk group which is actively used by the Database. The command is alter dismount FRA diusmount; (this will be run from sqlplus)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5bb0915a-8654-4500-a57e-ace8f97f4991" />

***

See it stops us with the error. Now there is an option where we can use:

alter diskgroup FRA dismount force;

This will dismount the disk group which is currently actively used by the database. But this would also result in data loss and database isnatnce down. So dont do this. Instead stop the dataase if you need to dismount it.

Lets stop the database then try to dismount it.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/86880c9d-7143-447d-92fa-2326647a5e87" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/34e7d7cd-bcb9-46f4-be64-15539e1f13f8" />

***

See this got dismounted normally. We cant event see the FRA Disk group from asmcmd lsdg. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2d3455d6-cdd3-4b04-8be1-ee368b4c33df" />

***

To again mount the disk group we need to use 
alter diskgroup FRA mount;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/61d3d012-35c4-48ed-8846-95c2a61c09e3" />

***

And see FRA is again visible inside asmcmd lsdg.

Now in real life production database, suppose we used crsctl start has, this started the ASM but sometimes ASM can't be started automatically due ti some disk group issue, like any disk group cant be mounted automatically. In that time we need manually mount the disk group. Then ASM will start then.

# Experiment with disk group mount and database starting up:

I dismounted the FRA diskgroup which is actively used by the database.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8a6657e1-d263-4ae9-b821-28839328377d" />

***

Then I turned on the database using srvctl start database -d dev. Then I was keeping eye on the alert log. See this specific part.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b001bb7f-4d7c-428d-b7b9-2d04e56b025c" />

***

This part specifically showed that ASMD mount disk group 1 DATA and its success. DATA disgroup was already mount. But FRA was not mounted, I manually dismounted FRA. But it also showed ASMD Mounted Disk group 2 FRA and its success. 

Another thig, after database started I checked the recovery file des parameter, and sure, it is showing FRA Disk there.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e570aef1-0956-4904-8f59-712a8751999b" />

***

I also cheched from the asmcmd and see that FRA is mounted there. See, the 1st command where I dismounted FRA and didn't mount it manually. This showed that database startup using srvctl automatically moumted the disk group FRA.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9bdf086d-1804-4cdb-83ca-d3828c7512b9" />

***

Now I again tried this with startup command to see whether it will do the automount as srvctl does?

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/440e0ce3-72a2-4564-b95d-4ac88366e61f" />

***

I again dismount and even see with asmcmd that it is dismounted.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de2ad936-b90a-4633-b709-d091e9f09cff" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/53d4abc1-d2eb-4b46-8c03-721d6f20f17f" />

***

It got started properly and also in alert log showed it mounted by ASMD. And again the FRA got auto-mounted.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/316792b6-4d55-4a8f-8678-6f43c06b6996" />

# ASM Monitoring:

SELECT NAME, STATE, TYPE, ROUND(TOTAL_MB / 1024, 2) "SIZE_GB", ROUND(FREE_MB / 1024, 2) "AVAILABLE_GB", ROUND((total_mb - free_mb) / total_mb * 100, 2) AS "USED%" FROM v$asm diskgroup;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8b10b7e8-558a-467d-a06b-2bd2a4fd1bef" />

***

See the Disk groups name, whether it is mounted or not, what is its redundancy type, what is its total size, how much is used and used %. In companies, there are processes in place, if this used% reached 80% DBA will get a email alert, if its 85% DBA will have to look into it immediately. if its 90% then DBA will have to take care of it. Then we need to follow those steps like we did before, like compress backup archivelogs, clean bavcked up archive logs, clean the audit trail logs which has passed its retention period, delete the trace and trm files according to the client policy all these thimgs and everything as much as client allows. Now if there is nothing to clean here then DBA need to ask the storage team for a new disk. 

Now by seeing the image, do you know how much GB will be the size of the new disk will be? Its 10 GB bevcause these disks are also 10 GB. 

