# Backup of a single query:


Like just taking the backup of employees table with the department id of 10:

**select * from employees where department_id = 10;**

Back up of just this query we can take with logical backup. 

### Now why do we need backup of a single query? 

Now imagine in a big industry like a huge bank. We need to shift or copy records of a single account to a different database, what then. 

In those times this type of backup is used. 

**expdp system/oracle dirctory=expbackup dumpfile=query.dmp logfile=exp4.log tables=hr.employees query='hr.employees:"where department_id = 10"'**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/035de13a-35f5-4bae-a1e9-f5751ab00ab5" />

# Logical Backup Script:


<pre>

backup.par


userid=system/oracle
directory=expbackup
dumpfile=query_managers.dmp
logfile=exp_query_1.log
tables=hr.employees
query='hr.employees:"where department_id=30"'   

</pre>

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c0d7d660-1d06-464b-8fdf-506bd7e7e37c" />


***
Execution:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/aca4b1cc-5d27-4a59-a751-1c9cb2421fe6" />


# Impdp:

mkdir /u01/imp_restore/

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/627ee9ae-2532-446c-9ad5-5d6ade79336b" />


cp /u01/exp_backup/schema_backup.dmp /u01/imp_restore/

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b789cae9-9857-405e-8f25-b20b4e0eae8f" />


create or replace directory imprestore as '/u01/imp_restore/';

grant read, write on directory imprestore to system;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f8bb9925-8d31-42d7-b082-c87120b6fe8a" />


## Schema:

impdp system/oracle directory=imprestore dumpfile=schema_backup.dmp logfile=imp1.log schemas=hr

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d72d723c-1ec2-4ae2-b748-002318d40fe8" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/eabfc3b5-2750-48cd-88d4-b9ac55a8986b" />


### To restore the schema in a different name:
 
impdp system/oracle directory=imprestore dumpfile=schema_backup.dmp logfile=imp1.log remap_schema=hr:new_hr

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c84a7457-6f92-418a-8d75-a19f6ab5cc01" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1fb7fb57-44ad-48f0-bb9a-88cf6bad3ca3" />


## Tablespace:

Now if the tablespace with its data files got deleted, then the impdp will not work as this tool can't create data file itself. It only can write on the already present data file. So the data files of same name and the tablespace has to be created manually before starting the restoration. 

To see the data file names in the tablespace see the sql file version of the full database dump file.

To get that:

impdp system/oracle directory=imprestore dumpfile=full_backup.dmp logfile=tbs.log sqlfile=full.sql

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d237ed41-f7ac-494e-bb53-fd6be1135e01" />

The sql file:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7720970a-717c-4584-bfbb-c76af0631380" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f35638ed-e588-498c-9736-0e051170122a" />



***
Currently we are dealing with the new tablespace so lets search for that one in the sql file. See we created a new tablespace and it appears at the sql file of the new full backup taken after creating the tablespace.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a6e4d818-362b-4624-811e-04b39d468cd2" />

***

Now create the tablespace again with the data file with the same name and location. Now running the impdp will restore the data in the tablespace. 

impdp system/oracle directory=imprestore dumpfile=tablespace.dmp logfile=imp1.log tablespaces=new


***

<img alt="Screenshot" style="max-width:100%; height: auto;"" src="https://github.com/user-attachments/assets/1f858dae-0a1b-47a2-83b8-81bac40879ea" />

# Full Database restoration on a different server using the full database dump file:

Bring the dumpfile, and the spfile to the different server. 

Create the database with the same sid in a new server using dbca. 

Now create the extra user defined tablespaces and data files.

Then run the impdp command with the dumpfile.

