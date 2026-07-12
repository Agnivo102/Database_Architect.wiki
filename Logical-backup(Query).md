# Backup of a single query:


Like just taking the backup of employees table with the department id of 10:

**select * from employees where department_id = 10;**

Back up of just this query we can take with logical backup. 

### Now why do we need backup of a single query? 

Now imagine in a big industry like a huge bank. We need to shift or copy records of a single account to a different database, what then. 

In those times this type of backup is used. 

expdp target system/oracle dirctory=expbackup dumpfile=query.dmp logfile=exp4.log tables=hr.employees query='hr.employees:"where department_id = 10"'

