# Production database server:

In production database we login through SSH by putty or other things, we dont get VM access. In some cases the client will not give the oracle user password but will give another user to login then add them to sudoer list, using that that user can go to oracle user (sudo su - oracle). 

In production servers there is a thing called bash profile, basically its file containing in the home directry of the user which will set the oracle encironment which we do (from . oraenv) by itself. There are separate bash profile files(containing the paths and directories like using export dir), one file for each database, by running it by ` /filename we can set the environment for each of the database. 

# Archive Log Monitoring:

If the customer asks you  that database is ot running then check 3 things:

### ps -ef | grep pmon

This will give the process monitor background processes which is currently running. This essestially shows that theb database is curently running. 

<img width="920" height="114" alt="image" src="https://github.com/user-attachments/assets/bb99937d-03f4-48dc-9641-215540355d5f" />

### Then check if the listsner is up and running or not.

ps -ef | grep tns

lsnrctl status listsner

<img width="1526" height="633" alt="image" src="https://github.com/user-attachments/assets/7a7d05d4-b7dd-4c68-aa64-4d277c8f8b8e" />

Then check the alert log. If the error contains the word archiver, the understand the error comes in archive log. 

Then check the status of the archive log space. If the space for fast recovery area got filled then it will not allow new transactions after the redo log files got filled. 

### Check the total space of the fra.

<img width="1041" height="291" alt="image" src="https://github.com/user-attachments/assets/f9647091-b74b-46dc-91b4-ec967b5f6742" />

***

Then check the total size of archive log from a view v$recovery_file_dest

select name, SPACE_LIMIT/1024/1024/1024 as space_limit, SPACE_USED/1024/1024/1024 as space_used, SPACE_RECLAIMABLE/1024/1024/1024 as space_reclaimable, NUMBER_OF_FILES from v$recovery_file_dest;

***

<img width="1904" height="171" alt="image" src="https://github.com/user-attachments/assets/41f1ef87-82ac-4cc6-a60f-cddc3b1caef5" />

***

We can also add a percentage to it by just a little maths. 

select name, SPACE_LIMIT/1024/1024/1024 as space_limit, SPACE_USED/1024/1024/1024 as space_used, SPACE_RECLAIMABLE/1024/1024/1024 as space_reclaimable, NUMBER_OF_FILES, (SPACE_USED/SPACE_LIMIT)*100 as percentage_used from v$recovery_file_dest;

***

<img width="1904" height="173" alt="image" src="https://github.com/user-attachments/assets/4a8d5516-5ba4-48a5-9473-0269cc598614" />

***

In our database only 5% is used, if the percentage gets to 100% then the database will not allow any tranaction. For that there are 2 option.

Deleting some existing files:

Inn FRA there are many files like the backup files, archive log file, 2nd control file. We can delete the archive log files, in the company this can vary, some client can give permission to delete the archive log, some won't give the permission. Always ask this from serniors. We can delete the archive log after the last backup was taken. Go to rman

delete archivelog until time 'sysdate-1';

***

<img width="1778" height="820" alt="image" src="https://github.com/user-attachments/assets/42acdc5a-e182-4645-aa9d-0ca298e5a4a2" />

***

we can also delete the previous archivelogs if last backup was taken 4 hours ago. 

delete archivelog until time 'sysdate-4/24';

***

<img width="851" height="184" alt="image" src="https://github.com/user-attachments/assets/e408f7c3-79b0-4265-9799-3f75880f00c0" />

***

<img width="1903" height="183" alt="image" src="https://github.com/user-attachments/assets/cb967db5-77de-401d-9e00-7890d0fa4c44" />

***

In our database we don't have archive log before the last 4 hours so it shpws this. But this command will delete all the previous archive logs which were the logs before 4 hours. Because see we already have the backup for the things before 4 hours anyway so we can do that. 

Now if we can't anymore delete the archive logs, then we have to increase the size:

***

<img width="1903" height="567" alt="image" src="https://github.com/user-attachments/assets/47655e4b-60ff-43af-8688-95babab23bf8" />

***

See the space has increased. 

Another thing, if we need more storage itself from the cloud we will also have the authority to get more space from the cloud, of course we need approvals from the management first. 

# File System Monitoring:

File system is another word for mount point which we see by df -h

<img width="992" height="334" alt="image" src="https://github.com/user-attachments/assets/61654f1a-44c7-47a2-82bf-85f0b161b3e8" />

If any of these becomes more than 80% we will get an email alert and its the dba's job to make it less.

We can check which file is containing which space by du -sh *

<img width="444" height="264" alt="image" src="https://github.com/user-attachments/assets/7b365183-5b77-40e1-bfa7-60646110b843" />

The app will have the highest lest go there. 

<img width="483" height="517" alt="image" src="https://github.com/user-attachments/assets/82c4bf0d-b735-40c9-b43a-ad0ae78fc2f2" />

Then go to oracle as its the highest. Now we can't delete anything from oradata, and the product which contains the database binary files and the aplication respectively. Lets go to admin. 

<img width="607" height="354" alt="image" src="https://github.com/user-attachments/assets/ee42c52f-2da9-4fde-a784-ee1bfab1a21c" />

Now in production database we can delete the audit trail files (a log which records everything that happens in the databse like this user executed this sql etc), every company has a retention policy that they will keep the audit trail files upto 1 months. We we can delete the previous audit trail files. 

<img width="1326" height="788" alt="image" src="https://github.com/user-attachments/assets/654a79a5-a4f4-489c-bb6a-c5ad47495c38" />

See there are huge number of files, of course we can; do this manually

find . -maxdepth 1 -type f -name "*.aud" | wc -l (command for knowing the count)

<img width="978" height="54" alt="image" src="https://github.com/user-attachments/assets/1d5de35f-3ee7-477f-9e5a-06ecbe30d084" />

So this command will delete everything before 1 month, 

find /u01/app/oracle/admin/super/adump -name '*.aud' -mtime +30 -exec rm {} \;

after mtime 30 denotes 30 days. See the number got changed from 245 to 20.

<img width="986" height="56" alt="image" src="https://github.com/user-attachments/assets/987c6959-604d-4bd4-8c6f-16fb6e708170" />

Now we can also delete another 2 things.

<img width="955" height="619" alt="image" src="https://github.com/user-attachments/assets/0aeb2e69-0a9a-4456-8b5d-0185d7c0c6eb" />

Check the locaction where the alert logs are present. Now we see many other files here too. There are called trace files (.trc) files and the (.trm) files are metedata about these trace files. 

Now what is a trace file, we know that alert log legs every thing that happens in the database every errors, but they don;t contain the full picture. These full picture is saved in this trace files, these are highly specific and detailed files containing this error, there are multiple trace files for mutiple things, and trm are the metedata about this files. Now if any error occurs in the database and the DBA can't correct this then we have to go to the oracle company, and they will also first alert logs. If they can't correct the error using alert log then they will ask for this trace and trm files. It is mainly for them. 

There is a tool called TFA (Trace file Analyser) which will automatically compress the required trace and trm files into one file for convinience for uploading, we just have to provide the timeframe. 

Now companies also have retention policies on these trace and trm files that they will keep the files upto 14 days. We can delete the previous ones after their retention period has passes using the same command. 

<img width="1499" height="89" alt="image" src="https://github.com/user-attachments/assets/ce156a3c-21f3-4e69-af2b-1a3bbbc5d07d" />

We can only delete these 3 files the audit files, trace files, trm files for getting more space. They all depend on the customers retention policies. 


