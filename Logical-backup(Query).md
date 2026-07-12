# Backup of a single query:


Like just taking the backup of employees table with the department id of 10:

**select * from employees where department_id = 10;**

Back up of just this query we can take with logical backup. 

### Now why do we need backup of a single query? 

Now imagine in a big industry like a huge bank. We need to shift or copy records of a single account to a different database, what then. 

In those times this type of backup is used. 

**expdp target system/oracle dirctory=expbackup dumpfile=query.dmp logfile=exp4.log tables=hr.employees query='hr.employees:"where department_id = 10"'**

# Impdp:

mkdir /u01/imp_restore/

cp /u01/exp_backup/schema_backup.dmp /u01/imp_restore/

create or replace directory imprestore as '/u01/imp_restore/';

grant read, write on directory imprestore to system;

## Schema:

impdp target system/oracle directory=imprestore dumpfile=schema_backup.dmp logfile=imp1.log schemas=hr

To restore the schema in a different name:
 
impdp target system/oracle directory=imprestore dumpfile=schema_backup.dmp logfile=imp1.log remaap_schemas=hr:new_hr

## Tablespace:

Now if the tablespace with its data files got deleted, then the impdp will not work as this tool can't create data file itself. It only can write on the already present data file. So the data files of same name and the tablespace has to be created manually before starting the restoration. 