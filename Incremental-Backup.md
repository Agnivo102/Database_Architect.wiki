# Backup of Undo File:

We don't restore undo data file in industry. In undo data file only those data block resides which currently has a lock applied to it due to an incomplete transaction. So we don't need to restore this data file though we take it in backup. Because see when we take backups we need that restore the files later if it got deleted. So undo data file which is in backup will be never needed in a later point of time when the transactions are already over. If it got deleted we create a new one and change the default undo tablespace to a new one by alter system command. 

**Create undo tablespace undo2 datafile 'path' size 20M autoextend on next 10M maxsize 100M;**

**Alter system set undo_tablespace = undo2 scope = both;**

This is how it's done in the industry using these commands. 

# Incremental Backup:

In real time database which are huge in industries like 100 TB. To take that backup it will be take a lot of time. So a scheduled backup is only taken when the transaction traffic is very less like midnight. So the concept of this Incremental Backup come into picture. 

2 types:-

## Incremental Differential Backup:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/27c5aefa-1b34-4daa-bb16-c0d24f50264d" />


As we can see from the image this is how its works. 

In a sunday a level 0 backup is taken. 

### Level 0 Backup: 

Same as Full backup i,e taken from the database creation time up to current point of time. Just at the end of the backup a note is attached with the time when the backup is taken. 

From monday a level 1 Backup is taken. 

### Level 1 Backup:- 

When taking a level 1 backup it will look for the time when the last level 1 backup is taken. If there is no level 1 backup present then it will look for the last level 0 backup. After finding it, only those datafiles backup will be taken which has been modified after the time of the last level 0 backup. If it finds a level 1 backup first then it will take the backup of those data files which has been modified later after the time of the last backup. 

If the process didn't find any previous level 0 backup it will take a level 0 backup.

### Reason for using this type of backup:

**This is used because in industry the database is huge like 100 TB. We don't have that much storage to take Full backup everytime as storage is expensive. So for that this is done. The size of a level 0 backup will be the same as the size of the database i,e 100 TB. The size of a level 1 backup taken from the time of the last level 0 or level 1 backup will be max 1- 10 TB (max only if there is a huge amount of transaction that day). This saves a huge amount of space. Also due to this mechanic that does a full backup at one time, the next backups taken in continuation after a regularly interval of time, continuing the flow of taking the backup of the changes that happens after the last backup, this makes sure we don't miss a thing and everything happening to the data's is backed up sequentially.** 

Now how is this feature works. In control files the timestamp of every backups taken is stored. Also it stores the SCN of each commits taking place. Through the time of commit it knows which modifications is done at which point of time and it can easily compare that time with he backup taking time which it stores. 

### How it happens in industry:

Incremental Differential backup happens like this. In sunday there is a level 0 backup. In Monday a level 1 backup is taken which takes the backup from the time of last level 0 backup which is sunday. In Tuesday another level 0 backup is taken which is from last level 1 backup which is monday. This is how the cycle goes. In an industry after some specific amount of time depending on the industry another level 0 Incremental backup is taken. Then the cycle goes on. 

Now if in Wednesday the Tuesday's backup got deleted then there is no problem as the new backup is taken from the last available level 1 backup i,e from Monday. This is not problem. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7b61ba05-2f01-40f4-9655-c4507ba53a99" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3a1a3d09-1ffa-4793-b509-a2d03c4ab39a" />


### Problem with Incremental Differential Backup:

The problem arises when Tuesday's backup got deleted in Thursday and Wednesday's backup is ok. Because in Thursday the process will try to find the last level 1 backup which it will find in Wednesday and it will start taking the backup after Wednesday's backup. The Tuesday's backup remains absent. Since the cycle got broken and the backups are taken part by part in continuous small backups (level 1 backup), Tuesday' data will be lost and cannot be recovered. This is a disadvantage with Incremental Differential backup. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ecc6c8c9-508d-4c3e-84dc-f355ce5b534f" />

In this case Wednesday's level 1 backup is available so the incremental differential backup process will take the backup from Wednesday. Tuesday's backup which got deleted has no way to be recovered and the cycle got broken. 

## Commands: 

**backup incremental level 0 database;**:<br>
To take incremental level 0 backup.<br>

**backup incremental level 0 database tag 'Level 0';**:<br>
 Add a tag to the backup to know which backup is which better.<br>

**backup incremental level 1 database tag 'Level_1';**:<br>
Takes a level 1 incremental backup. 

### Lets take a incremental differential backup:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/71b721cd-ce54-43d7-8e73-fb1d1373832a" />

See with list backup we can see the tag and the type of backup (0 or 1).

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6e81e1e9-04db-436f-bf3d-a209b83acd04" />

We can use **restore database level_0;** (the tag name we used and it will start restoring from this backup.

Level 1:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/729b0677-11a0-4afa-84b1-99a0debd23e1" />




# Incremental Cumulative Backup;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4bc72698-f51f-483f-bd33-4973e7a7a7e6" />

For Incremental Cumulative Backup the first step is the same as taking a Incremental Differential Backup which is taking a level 0 backup. The place where it differents is that in case of Cumulative level 1 backup, the backup is always taken from the time of the last level 0 backup, it will not be taken from last level 1 backup like in case of differential even if last level 1 backup is present like shown in the picture. 

## Pros:

This makes it much more durable and has less risk of breaking the cycle like it can with Incremental Differential backup. And in the end of a weak the backups of the starting days of the weak can be safely deleted to save more space as nothing is getting lost in this case as long as the last level 1 backup stays intact. 

## Cons:

The disadvantage is that that this takes nuch more space than Incremental Differential Backup for obvious reasons as in this case the size of level 1 backups is much more. So this is more expensive.  

### Commands:

For cumulative and differential backup the command is same for level 0 backup. 

**backup incremental level 0 database tag 'level_0_cumulative';**<br>

**backup incremental level 1 cumulative database tag 'level_1_cumulative';**<br>
Takes a cumulative type level 1 backup. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3b6746ff-4aef-4928-86b7-9bcd8df1a1d6" />

By using tag we can differentiate between cumulative and differential tyoe backup as there is no other way to differentiate them. 

## View to checkup details on backups:

v$backup_set_details

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bd4c84b4-0e7b-477d-b779-572e6234a3b9" />

**select incremental_level, to_char(start_time, 'dd/mm/yyyy HH24:mi:ss'), to_char(completion_time, 'HH24:mi:ss'), pieces, status from v$backup-set_details;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0830b579-ab8a-40cd-8c44-9af1541de924" />

Status A is available. 

Now lets delete one backup and see in the view. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a619bf9e-9bf5-4cdd-80b3-74d265d5635d" />

Doing a alter system log switch refreshes the control file in database memory. So after deleting the backup and deleting expired backup in rman tool using log switch refresh the comtrol file and removes the deleted backup from the list. 