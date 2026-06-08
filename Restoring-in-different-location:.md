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

Restore spfile from 'location';



This will restore the pfile. 



