# Restoring database from backup in different machine:

## Step 1: 

First take a copy of the backup file in separate machine. You can do it over network using scp or you can use the shared folder to do this. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/43173d4a-6fbd-45e6-9743-1612e7b6f2bd" />


## Step 2: 

Next step is creating an oracle environment for the database in the other server. For the edit the Pratap file just like we do during database creation manually. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/12755d50-e2a0-422e-bc4c-a87800ac0044" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d21d3f23-8e5c-4a79-b769-2db8a20bcfca" />


## Step 3:

Next step is creating the password file. You can create a new one with the same password for the database or copy that databases password file. Here I have copied the password file of another database with the same sys user password.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5d7c47c9-010f-4a6b-8b21-2b7b7b84f998" />


## Step 4:- 

Now go into rman tool. Currently we don't have spfile or pfile. So we can't use the sqlplus to start the database. But the rman tool can forcefully start the database into nomount state even without the spfile. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a3b3fbac-eaf2-4032-a4ed-85419fbbbc92" />


Startup nomount;

## Step 5:-

Now that the database is started run this command to restore the spfile from the backup.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d118823e-2ced-480a-8c21-87b4e02baf3d" />

This one is for the spfile and control files.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f89d106e-5f6a-4588-9b71-4cb289b6cc2c" />

This one is for the data files, like remember the tag name which I had given. 

**Restore spfile from 'backup location';**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/353041ed-5c76-4498-b5c8-27ecb4a75bda" />

This will restore the spfile. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/995c0306-5935-4fe9-9739-6f5cd25b5ddb" />

This will also create the pfile. 

## Step 6:

Now open the pfile in another terminal and create the locations where the control files and data files and audit dump file is saved. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/17b80d3d-877c-49e3-8fda-2fa1e84ff062" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f7995957-03b2-429e-ad12-44b51ccbce52" />

## Step 7: 

Now shutdown the database from RMAN tool and start it up to nomount again inside sqlplus. This time the database will use the spfile to startup.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/247346a6-c462-421f-8263-6f48d721508a" />

## Step 8:

Now go to RMAN tool again and restore the control file.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1a50d626-f36e-4422-bdfa-cce8d924a8ca" />

## Step 9: Now mount the database and restore the datafiles. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f185e8aa-48e2-4697-a8ab-623941eff04d" />

Now in control file which is the physical repository of backups, it is written that last backup was saved in the fast recovery area location of the other machine. So if we used the command **restore database;** it will try the restoration by using the backup from there but nothing is present here. 

So now we have to use this command: **catalog start with '/u01/backup';** to tell the control file to use those files as backup. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1efbafc4-44d1-480e-a8eb-47cbba222f82" />

## Step 10:

Now restore the database.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e1faa69d-b9ef-49c2-a998-79ee24ba7ee8" />


***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/045256b3-7943-425e-8cbe-783760fd8d4a" />

Now open the database. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/27f7b2ba-93b3-4811-ae02-edf9c75747a9" />


# Restoring database in a completely different location in u02 directory in a different machine.


