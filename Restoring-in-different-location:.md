# Restoring database from backup in different machine:

## Step 1: 

First take a copy of the backup file in separate machine. You can do it over network using scp or you can use the shared folder to do this. 

<img width="1923" height="991" alt="image" src="https://github.com/user-attachments/assets/43173d4a-6fbd-45e6-9743-1612e7b6f2bd" />


## Step 2: 

Next step is creating an oracle environment for the database in the other server. For the edit the Pratap file just like we do during database creation manually. 

## Step 3:

Next step is creating the password file. You can create a new one with the same password for the database or copy that databases password file. 

## Step 4:- 

Now go into rman tool. Currently we don't have spfile or pfile. So we can't use the sqlplus to start the database. But the rman tool can forcefully start the database into nomount state even without the spfile. 

Startup nomount;

## Step 5:-

Now that the database is started run this command to restore the spfile from the backup.

Restore pfile from 'location';

This will restore the pfile. 



