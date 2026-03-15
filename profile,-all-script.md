
role_role_privs


profile:



dba_rofiles


If someone asks dba to grant all the privileges of an existing user it will mean to grant the system, object and roles of that existing user to the new user not all privileges (insert, select, update, delete) on the objects owned by that user.

its script:

set heading off
set feedback off
set echo off
spool /home/oracle/grant_revoke_temp.sql
select 'grant '||privilege||' to &new_user;' from dba_sys_privs where lower(grantee) like '&another_user';
select 'grant '||granted_role||' to &new_user;' from dba_role_privs where lower(grantee) like '&another_user';
select 'grant '||privilege||' on '||owner||'.'||object_name||' to &new_user;' from dba_tab_privs where lower(grantee) like '&another_user';
 where lower(owner) like '&&another_user' and lower(object_type) like 'table';
spool off
@/home/oracle/grant_revoke_temp.sql
set heading on
set feedback on
set echo on