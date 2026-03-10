# Change the password of an user:

<img width="553" height="427" alt="image" src="https://github.com/user-attachments/assets/9559f2e5-c9ec-4baa-a667-1fc6ec276871" />


# Unlock an user account:
<img width="734" height="103" alt="image" src="https://github.com/user-attachments/assets/43267d4f-0158-466d-be97-059b8e733c94" />



# Script for giving privilege to user:

select owner, object_name, object_type from dba_objects where lower(owner) like 'hr' and lower(object_type) like 'table';


select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';

This is due to this:


spool /home/oracle/nik_privs
select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';


<img width="1517" height="220" alt="spool feature" src="https://github.com/user-attachments/assets/cd1bfc03-1933-4468-af33-080bfcb6ec8c" />


### privilege.sql

**set heading off**<
**set feedback off**
**set pagesize 100**
**set echo off**
**spool /home/oracle/nik_privs.sql**

**select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';**

**spool off**
**set heading on**
**set feedback on**
**set echo on**
**@/home/oracle/nik_privs.sql**

Grant scripts object privilege:

<img width="1345" height="314" alt="grant script" src="https://github.com/user-attachments/assets/033a7685-227a-4916-a69c-bd770a82bf06" />

<img width="1456" height="806" alt="grant script wr 1" src="https://github.com/user-attachments/assets/96e959c1-f910-4417-b646-0893cdde873c" />

<img width="1299" height="749" alt="grant script wr 2" src="https://github.com/user-attachments/assets/27ce5dd1-1bc5-417d-8816-937dffa705ff" />

<img width="1078" height="381" alt="grant script wr 3" src="https://github.com/user-attachments/assets/364da4cc-f0b4-4e79-aec8-76db8dc2809e" />
 

Grant script system privilege:

set heading off
set feedback off
set echo off
spool /home/oracle/grant_revoke_temp.sql
select 'grant '||privilege||' to &user;' from dba_sys_privs where lower(grantee) like '&another_user';
spool off
@/home/oracle/grant_revoke_temp.sql
set heading on
set feedback on
                `
<img width="1073" height="814" alt="grant script system" src="https://github.com/user-attachments/assets/74156118-c931-4086-aae5-1e6341550eca" />

Grant script for both system and object privilege:

set heading off
set feedback off
set echo off
spool /home/oracle/grant_revoke_temp.sql
select 'grant '||privilege||' to &user;' from dba_sys_privs where lower(grantee) like '&another_user_for_system_privilege';
spool off
@/home/oracle/grant_revoke_temp.sql

spool /home/oracle/grant_revoke_temp.sql
select 'grant insert, select, update, delete on '||owner||'.'||object_name||' to &user;' from dba_objects where lower(owner) like '&owner_for_object_privilege' and lower(object_type) like 'table';
spool off
@/home/oracle/grant_revoke_temp.sql
set heading on
set feedback on

<img width="1852" height="838" alt="image" src="https://github.com/user-attachments/assets/810a49cd-4afd-42c3-a6b2-1611966c6cdf" />

<img width="1047" height="724" alt="image" src="https://github.com/user-attachments/assets/aa90af21-822a-455d-ace5-e111408cd6d9" />



                `
Revoke script for both system and object privilege:

set heading off
set feedback off
set echo off
spool /home/oracle/grant_revoke_temp.sql
select 'revoke '||privilege||' on '||owner||'.'||table_name||' from &user_revoke_object_privileges;' from dba_tab_privs where lower(grantee) like '&user';
spool off
@/home/oracle/grant_revoke_temp.sql

spool /home/oracle/grant_revoke_temp.sql
select 'revoke '||privilege||' from &user;' from dba_sys_privs where lower(grantee) like '&user_revoke_system_privileges';
spool off
@/home/oracle/grant_revoke_temp.sql
set heading on
set feedback on

<img width="1023" height="727" alt="image" src="https://github.com/user-attachments/assets/ba41eea3-38f4-4485-a00a-7d99d177c3c5" />

<img width="1473" height="807" alt="image" src="https://github.com/user-attachments/assets/885f6147-2017-4ff5-917c-93670f3fa742" />

<img width="1205" height="656" alt="image" src="https://github.com/user-attachments/assets/cf5ef616-7685-4d09-8b2a-c160b448acee" />



***

# Role

create role newbie_hr;

<img width="303" height="79" alt="image" src="https://github.com/user-attachments/assets/4b569b9c-815c-42cd-bbc7-0ea804f1314e" />

<img width="943" height="111" alt="image" src="https://github.com/user-attachments/assets/02759a36-9b46-443a-9c08-54d4b212def0" />


grant select, insert on hr.employees to rolename;

grant create session to rolename;


<img width="1455" height="520" alt="image" src="https://github.com/user-attachments/assets/603af8b1-8d22-4fff-8db3-15cca12b6fc2" />


desc role_tab_privs

<img width="1661" height="477" alt="image" src="https://github.com/user-attachments/assets/2a016e53-2ef8-499f-9adb-78885581659b" />




grant rolename to agnivo;


<img width="1097" height="232" alt="image" src="https://github.com/user-attachments/assets/0c51dba4-0466-4bb6-a37c-27f738efa78e" />

<img width="1610" height="261" alt="image" src="https://github.com/user-attachments/assets/36f4cc77-1b0e-4c20-a099-be563c032bfd" />


We can assisgn one role to another role. 

dba is also a role. we can assign that to an user.

