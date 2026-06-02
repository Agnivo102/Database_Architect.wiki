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

### Reason for using this type of backup:

**This is used because in industry the database is huge like 100 TB. We don't have that much storage to take Full backup everytime as storage is expensive. So for that this is done. The size of a level 0 backup will be the same as the size of the database i,e 100 TB. The size of a level 1 backup taken from the time of the last level 0 or level 1 backup will be max 1- 10 TB (max only if there is a huge amount of transaction that day). This saves a huge amount of space. Also due to this mechanic that does a full backup at one time, the next backups taken in continuation after a regularly interval of time, continuing the flow of taking the backup of the changes that happens after the last backup, this makes sure we don't miss a thing and everything happening to the data's is backed up sequentially.** 

Now how is this feature works. In control files the timestamp of every backups taken is stored. Also it stores the SCN of each commits taking place. Through the time of commit it knows which modifications is done at which point of time and it can easily compare that time with he backup taking time which it stores. 

### How it happens in industry:

Incremental Differential backup happens like this. In sunday there is a level 0 backup. In Monday a level 1 backup is taken which takes the backup from the time of last level 0 backup which is sunday. In Tuesday another level 0 backup is taken which is from last level 1 backup which is monday. This is how the cycle goes. In an industry after some specific amount of time depending on the industry another level 0 Incremental backup is taken. Then the cycle goes on. 

Now if in Wednesday the Tuesday's backup got deleted then there is no problem as the new backup is taken from the last available level 1 backup i,e from Monday. This is not problem. 

### Problem with Incremental Differential Backup:

The problem arises when Tuesday's backup got deleted in Thursday and Wednesday's backup is ok. Because in Thursday the process will try to find the last level 1 backup which it will find in Wednesday and it will start taking the backup after Wednesday's backup. The Tuesday's backup remains absent. Since the cycle got broken and the backups are taken part by part in continuous small backups (level 1 backup), Tuesday' data will be lost and cannot be recovered. This is a disadvantage with Incremental Differential backup. 

Incremental Cumulative Backup;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4bc72698-f51f-483f-bd33-4973e7a7a7e6" />



## Commands: 

**backup incremental level 0 database;**: 
To take incremental level 0 backup.<br>

**backup incremental level 0 database tag 'Level 0';**:
 Add a tag to the backup to know which backup is which better.(br>

## View to checkup details on backups:

v$backup_set_details

<img width="731" height="755" alt="image" src="https://github.com/user-attachments/assets/bd4c84b4-0e7b-477d-b779-572e6234a3b9" />

**select incremental_level, to_char(start_time, 'dd/mm/yyyy HH24:mi:ss'), to_char(completion_time, 'HH24:mi:ss'), pieces, status from v$backup-set_details;**
