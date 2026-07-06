# Logical Backup:

Taking backup in sql format. In logical backup we can take the backup of a schema, table, tablespace, a single row etc. In physical backup it takes the backup block by block i,e the backup of files but in logical backup it takes the backup in sql format i,e from the creating of the database to the now all the sql statements executed on the database will be saved as a backup.

Logical backup's size will be less than physical backup instead of the actual files the sql statements are getting stored as backup.

It doesn't store the actual data but stores all the insert, update, delete, grant, revoke, alter etc statements run on the database. So the database can be recovered using those statements. 

Using ExpDp (Export Data part), Restoration using ImpDp( Import Data Part)

## Creating the directories:


### Physical:

mkdir /u01/exp_backup

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6bb925e6-a3c2-424e-85e5-77bc0b4dcdd7" />

***


### Logical:

**create directory expbackup as '/u01/exp_backup';**

We created the physical directory but we need a logical directory in the database to start the backup. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6e557174-aed1-432d-9f74-985007ac0173" />


***

### Granting read write access to an user:

**grant read, write on directory expbackup to system;**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5a8227f7-d08a-427b-b7ca-e67db3ff8dba" />

***


**dba_directories: A view to see the logical directories in the database.**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a38fb329-d433-4882-8dba-a02481342f58" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/85c06764-8bcb-479d-bc70-cf92b8ebd898" />

***

Now use the tool to create a backup. 

### Full Database Backup:

**Command:**
expdp system/oracle directory=expbackup dumpfile=full_backup.dmp logfile=exp.log full=y parallel=4

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/71c3c670-1bac-48e1-8b23-d1321de4e5d6" />

**Process:**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3b6f0d0d-374d-4741-b10d-64ccf9d50dc2" />


***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9df12752-8020-465c-8bec-1c5b88ff6e75" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/46d4aa8b-864c-46c0-b665-67a21ba2615e" />

***

**In the location:**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e43acf1b-5321-4f56-bbb5-209e333c453f" />

### A schema:

expdp system/oracle directory=expbackup dumpfile=schema_backup.dmp logfile=exp1.log schemas=hr parallel=4

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8e0bf686-3614-4bd0-8130-7a3ac31c8f2f" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d7f7fbcc-e78f-4607-be36-478acb883367" />


### A table:

expdp system/oracle directory=expbackup dumpfile=table_backup.dmp logfile=exp2.log tables=hr.employees parallel=4

or we can also take backup of multiple tables.

expdp system/oracle directory=expbackup dumpfile=table_backup.dmp logfile=exp2.log tables=hr.employees,hr.location parallel=4


***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/66c0ccf3-2dea-430a-810d-1bfa96f55da9" />

***

### A tablespace:

expdp system/oracle directory=expbackup dumpfile=tablespace_backup.dmp logfile=exp4.log tablespaces=users parallel=4

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d9ab0a26-f538-47dd-a2d0-77494eafcadf" />
