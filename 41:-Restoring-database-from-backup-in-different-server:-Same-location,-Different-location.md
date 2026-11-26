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


# Restoring database in a completely different location in u02 directory in a different machine. That is, its data files and control files will be in u02 directory.

## Step 1: 

First create the directory. The copy the backup files in that directory.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/992bbd11-54fa-4d1b-9c4a-a858d88c3074" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1b3992cb-effa-4f2f-9d34-5baa6c8d1b04" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1cc54824-10c6-4760-b20f-f51efe24f486" />


## Step 2:


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/84b8f67e-ae57-4ff7-8fe5-aa9e6eedc122" />

## Note: 

This one is showing strange errors don't know why. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e59dda6e-5a15-48bb-b1e0-48b60f1a222c" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b4b2e141-ce86-4023-a79f-49511cb48209" />


Lets do this with the prod database backup files from the previous again. The backup files are already moved to a different location. 

## Step 2 again: 

Start the Rman tool with prod database. Restore spfile in there. And create pfile from it. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d301f071-6a15-4356-a55b-873a2d5dcfe3" />


***


## Step 3: 

Now to change the location of the files we need to change the locations of the control files in the spfile.

**This was the previous state of the file.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/af275256-0bb6-4374-8666-2c8f1412cc64" />

**I changed it to this.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3867f7eb-4e3e-43cc-994f-7ba776e2887d" />

## Step 4: 

Now delete the spfile and create the spfile again from the updated pfile.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8f329c7f-13f0-478c-8f03-1d5cd6296678" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/df14a298-111a-4191-8454-effe5df84e17" />


## Step 5:

Now restart the database in nomount state and restore the control file. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ed10b91b-f25e-4ec2-930b-8766bc3e82c1" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8e5afba9-625f-40cb-8ad9-e9db12f2b6f2" />

See control files got restored in the new place.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/84b2d917-61bb-4cae-8c07-70df470c58eb" />

## Step 6:

Now the next step is to change the control file which contains the location of the datafiles. We need to change that from the previous location.

The control file looks completely in-editable directly as its a binary file. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3d015806-dcee-48ba-8372-398480196a16" />

**We also can't do the changes like this by changing tablespace. Tablespace cannon be altered until the database is  in open state and we can't open the databasw unless the data files are properly in place.**

**I also tried to check the spfile and control completely using the v$parameter view and don't see any property for data files which we can chnage using alter system.**

## The datafiles gets restored in the previous location as I couldn't change the control file.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b3e7c9df-9910-4f43-bee6-59513d85e8d4" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/469d4b9b-9736-4a80-a544-74946515a6d5" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7a74c259-63e6-4e1f-affa-4d46c5c13d37" />

The control files are in different space but the data files are in the previous place.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d5454e79-d7c9-45b7-966e-5eb6a1608b0c" />


## Steps 7:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/676babd8-10b0-4818-810a-a38563203928" />

Success:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f51a6ffd-3267-4c54-8f3d-3263a739c538" />

Finish:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de96da51-e7f8-4d50-aea1-d231ef8f444b" />


## Note: One important thing. The server from where the database originally existed and the server where the database backup s copied they both need to have the same memory specification i,e same hard disk space and same RAM. Or restoration won't work. 
