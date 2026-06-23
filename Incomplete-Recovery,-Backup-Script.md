# Incomplete Recovery:

When the recovery of a database remains incomple not complete this is called incomplete recovery. 

## When to use this:

Like for example we have created a table some hours back and it got deleted by mistake. We can then restore that deleted table by recovering our database to the state as it was before the time of deletion. There are 2 ways of doing it. 

### i. Using timestamp of deletion:

We need to know when the table got deleted and we can use that time to restore our database as it was 1 second before. 

### ii. Using SCN Number

We can also use SCN number to do the incomplete recovery. When we commit the background process CKPT takes the SCN number of the time of commit and put it in the header of datafile. We can use that for the recovery. 

**For this recovery to work there needs to be an active backup of the database. The restoration will use the archive logs to do the recovery.** 


## How this is different from Complete Recovery: 

As for why this is called incomplete restoration. In case of complete restoration or recovery we recover the whole thing, the things happened between the creation of the database uoto current time everything is recovered. But this will complete our objective of recovering an important table if its deleted by mistakenly. This is possible with the incomplete recovery which recovers the database to the state it was before the table got deleted. So this is called incomplete recovery as the whole thing (the deletion of the table) doesn't get recovered. 


## 1st Way: By using timestamp:


We can do this incomplete recovery by 2 ways. First is by using the timestamp before deletion. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3fcd7d87-01de-4b76-873c-a06672222730" />

***

Now don't forget to commit the table.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6e6ef2b1-e61c-409e-9169-00c328f867c9" />

***

We have created an user and a table with it. Now lets see what is the current timestamp so that we can use it for our incomplete recovery. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/30453773-0748-47e3-a75b-d6d61be8e8e7" />

***

Now lets delete the table. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1550a755-071c-43b0-92aa-bc42c5987751" />

***

Now we have to take the database to mount state and go to the rman tool. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/da3088bd-e4f5-4fff-ac79-cec6f608047e" />

***

### Script: 

**run**<br>
**{**<br>
**set until time "to_date('22-06-26 22:40:55','dd-mm-yy hh24:mi:ss')";**<br>
**restore database;**<br>
**recover database;**<br>
**alter database open resetlogs;**<br>
**}**

This line set until time tells the process to do the recovery until this timestamp. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3a2c8186-1f8f-43bb-bdab-0c08457d4e79" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/82604737-5a6e-4fe9-819b-4dd2236add19" />

***


Also we need to reset the logs after recovery. This reset logs is also required after incomplete recovery just like after recovering comtrol file. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cdc6b1e7-9b49-43f5-b54d-21efb63cfa1d" />

***

See the table is back again.


## 2nd Way: By using SCN number

2nd is by using the SCN number of the last commit before the deletion of the deletion of the table. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ad7c87ce-a150-4569-852e-fa1bcaaa5b73" />

***

We will use this SCN number to recover. This time lets delete the whole user itself. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/123761eb-1f70-4c73-a2e6-40e807e0b7e3" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/72d46b5a-28cd-4018-ad4f-f0373c70dfe8" />

***

**run**<br>
**{**<br>
**set until scn 2401342;**<br>
**restore database;**<br>
**recover database;**<br>
**alter database open resetlogs;**<br>
**}**

This line set until scn tells the process to do the recovery until the time this SCN number was in the header of the datafile.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5c1d34ba-2a23-4175-9890-3dc5f7368570" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8971ed4e-b4c3-476c-982d-ffe9491e0457" />

See the user and its tables are back. 


# Backup script:

Now in industry they don't run backup by typing code. There are scripts for that. And there is a scheduler crontab in linux. This scheduler is used to schedule backup scripts to run a specific time in a regular basis. This scheduler is not oracle's application but its Linux's tool. And for this scheduler to work the backup script will have to be a shell script. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/acc4c147-0e01-4785-a8be-eb05b7bc8f80" />

### Backup.sh

**export ORACLE_SID=prod**<br>
**export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1**<br>
**export PATH=$ORACLE_HOME/bin:$PATH**<br>
**export LOG_DIR=/u01/backup/**<br>
<br>
**rman target / log=$LOG_DIR/full_backup_$(date +%d%m%Y).log <<EOF**<br>
<br>
**run**<br>
**{**<br>
**delete noprompt expired backup;**<br>
**backup database plus archivelog;**<br>
**}**<br>
**exit;**<br>
**EOF**<br>
~       

***

### Explanation:

This backup script will store a log. Like how to we understand what backups were taken and what happened. Through the logs. 

**export ORACLE_SID=prod**<br>
**export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1**<br>
**export PATH=$ORACLE_HOME/bin:$PATH**<br>
**export LOG_DIR=/u01/backup/**<br>
This 4 lines to set the paths the script will need in linux environment variables. Oracle sid and home is already known. Path variable is for getting the sql and rman prompt. Log directory is where the log will be stored.<br>
<br>
**rman target / log=$LOG_DIR/full_backup_$(date +%d%m%Y).log <<EOF**<br>
This line is so that what happens in the rman tool will be stored in the log. Everytime the script runs it will create a new log file with current date and store the logs in it. 
<br>
<br>
**run**<br>
**{**<br>
**delete noprompt expired backup;**<br>
This line is for like when we try to delete expired backup it always asks our permission right? To enyer yes or no. This line forces to not ask that and to delete the expired backup without asking anything. <br>
**backup database plus archivelog;**<br>
**}**<br>
**exit;**<br>
**EOF**<br>

Deleted previous backups. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ffff7216-bcd7-47d4-a808-808ac1480ca4" />

***

Run the script:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b3b2ec1f-02b8-4362-a019-961e1f17a9e0" />

***

See the backups are back. Lets check the log. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6003d69e-f0f7-4681-875d-99966afca4ab" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/76a051bf-37a0-4b4d-ade9-ecdf541b5bc7" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d53dcd20-c384-4c67-ba5b-ca1b4dbc7e2f" />



