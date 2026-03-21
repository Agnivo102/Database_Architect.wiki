# Granting role to another role:

We can grant a role to another role. We can see from this view that what role has what role granted to it. 

**Desc role_role_privs**

**select grantee, granted_role from dba_role_privs where grantee like 'HR';**

<img width="784" height="151" alt="roles for hr user" src="https://github.com/user-attachments/assets/b4a159ad-3978-4a21-8f1b-665a8cdb3b83" />

### Script for granting role of one user to another user:

<img width="1030" height="185" alt="script for granting role of another user" src="https://github.com/user-attachments/assets/d67e8ba7-f498-46d0-bace-9c6f54323b91" />




# Profile:

A profile can be assigned to an user. It can limit the user. For example through profile we can limit any user to only be able to create one session at any point of time. That will make sure that user can only login at once at at the same time. We can create more limits for any user with profile. 

### View to see profile details:

dba_rofiles

**select profile, resource_name, resource_type, limit from dba_profiles where profile like 'DEFAULT';**

<img width="978" height="490" alt="roles for hr user and profiles" src="https://github.com/user-attachments/assets/1c691a49-28ba-4f57-af96-d45a756a37f8" />

### Joining users view with profile view:

select a.username, a.user_id, b.profile, b.resource_name, b.resource_type, b.limit from dba_users a inner join dba_profiles b on a.profile = b.profile where a.default_tablespace like 'DAMMY';

Here we limit the output with using the tablespace name.


<img width="1757" height="759" alt="joining profile and users" src="https://github.com/user-attachments/assets/e9856136-7d08-4fc8-93ed-cb89987d1048" />



## Improtant Note:

If someone asks dba to grant all the privileges of an existing user it will mean to grant the system, object and roles of that existing user to the new user not all privileges (insert, select, update, delete) on the objects owned by that user.

### Its script:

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