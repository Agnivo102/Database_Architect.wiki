# Production database server:

In production database we login through SSH by putty or other things, we dont get VM access. In some cases the client will not give the oracle user password but will give another user to login then add them to sudoer list, using that that user can go to oracle user (sudo su - oracle). 

In production servers there is a thing called bash profile, basically its file containing in the home directry of the user which will set the oracle encironment which we do (from . oraenv) by itself. There are separate bash profile files, one file for each database, by running it by `

# Monitoring:

If the customer asks you  that database is ot running then check 3 things:

ps -ef | grep pmon

This will give the process monitor background processes which is currently running. This essestially shows that theb database is curently running. 

<img width="920" height="114" alt="image" src="https://github.com/user-attachments/assets/bb99937d-03f4-48dc-9641-215540355d5f" />

Then check if the listsner is up and running or not.

ps -ef | grep tns
lsnrctl status listsner

<img width="1526" height="633" alt="image" src="https://github.com/user-attachments/assets/7a7d05d4-b7dd-4c68-aa64-4d277c8f8b8e" />

Then check the status of the archive log space. If the space for fast recovery area got filled then it will not allow new transactions after the redo log files got filled. 

Check the total space of the fra.

<img width="1041" height="291" alt="image" src="https://github.com/user-attachments/assets/f9647091-b74b-46dc-91b4-ec967b5f6742" />

Then check the total size of archive log from a view v$recovery_file_dest

select name, SPACE_LIMIT/1024/1024/1024 as space_limit, SPACE_USED/1024/1024/1024 as space_used, SPACE_RECLAIMABLE/1024/1024/1024 as space_reclaimable, NUMBER_OF_FILES from v$recovery_file_dest;

<img width="1904" height="171" alt="image" src="https://github.com/user-attachments/assets/41f1ef87-82ac-4cc6-a60f-cddc3b1caef5" />

We can also add a percentage to it by just a little maths. 

select name, SPACE_LIMIT/1024/1024/1024 as space_limit, SPACE_USED/1024/1024/1024 as space_used, SPACE_RECLAIMABLE/1024/1024/1024 as space_reclaimable, NUMBER_OF_FILES, (SPACE_USED/SPACE_LIMIT)*100 as percentage_used from v$recovery_file_dest;

<img width="1904" height="173" alt="image" src="https://github.com/user-attachments/assets/4a8d5516-5ba4-48a5-9473-0269cc598614" />

In our database only 5% is used, if the percentage gets to 100% then the database will not allow any tranaction. For that there are 2 option.

Deleting some existing files:

Inn FRA there are many files like the backup files, archive log file, 2nd control file. We can delete the archive log files, in the company there are retention policy
