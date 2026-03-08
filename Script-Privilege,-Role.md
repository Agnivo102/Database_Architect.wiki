# Change the password of an user:

<img width="553" height="427" alt="image" src="https://github.com/user-attachments/assets/9559f2e5-c9ec-4baa-a667-1fc6ec276871" />


# Unlock an user account:
<img width="734" height="103" alt="image" src="https://github.com/user-attachments/assets/43267d4f-0158-466d-be97-059b8e733c94" />



# Script for giving privilege to user:

select owner, object_name, object_type from dba_objects where lower(owner) like 'hr' and lower(object_type) like 'table';


select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';

This is due to this:


spool /home/oracle/nik_privs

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


***

# Role

create role role_name;

grant select, insert on hr.employees to rolename;

grant create session to rolename;

desc role_tab_privs

select 'grant select, insert on '||owner||'.'||'object_name'||' to rolename;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';


grant rolename to agnivo;

We can assisgn one role to another role. 

dba is also a role. we can assign that to an user.