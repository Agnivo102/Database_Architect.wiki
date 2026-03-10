# Change the password of an user:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9559f2e5-c9ec-4baa-a667-1fc6ec276871" />


# Unlock an user account:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/43267d4f-0158-466d-be97-059b8e733c94" />


# Script for giving privilege to user:

**Hr user owns this tables.**

**select owner, object_name, object_type from dba_objects where lower(owner) like 'hr' and lower(object_type) like 'table';**

There are 2 approaches for this. The semi automated and fully automated. 

### The seni automated approach. 


**select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';**

Then copy and paste all the output in a new sql prompt and they will get executed one by one and will give the privileges to the user.

The above select statement's meaning is this. We can use select like this

**Select 'Name', first_name from hr.employees where employee_id = 102;**

This will give 2 fields, the first one is Name and the other as the first name of the record with id 102. Lets say Peter.  

**Select 'Name='||first_name from hr.employees where employee_id = 102;**

This will give 1 field with a value something like Name=Peter. The text gets concatinated with the value of first_name name of id 102 (Peter) due to the concatenation operator (||). This is how the above select statement will correct create all the grant statements by itself for execution. 

But this is still a semi automated approach as we are having to copy paste ourselves. For that there is an automated approach. 

### The automated approach. 

There is a feature in oracle called spool. 

**spool /home/oracle/nik_privs**<br>
**select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';**


After the first line with spool whatever we write below it and its output all of it will be redirected to the file we gave (/home/oracle/nik_privs). 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cd1bfc03-1933-4468-af33-080bfcb6ec8c" />

Then we can execute it and get the whole process done automated. We can put the select statement and spool in a .sql script and execute it to get the whole process automated and reusable. 


### Sql Script for granting privileges:

**set heading off**<br>
// The heading is the heading of the output of a select statement the one with the field names. The 1st line turned that off since we only need the outputed grant statements to execute.<br>
**set feedback off**<br>
// Feedback is the line we get after the output telling us how many rows got selected. This line turned that off too.<br>
**set pagesize 100**<br>
**set echo off**<br>
**spool /home/oracle/nik_privs.sql*<br>
//The below line will get redirected to the file given in the spool.During execution of the sql script the select statement will get executed and the generated grant statements will redirected to the file. 

**select 'grant select, insert on '||owner||'.'||'object_name'||' to agnivo;' from dba_objects where lower(owner) like 'hr' and object_type like 'TABLE';**<br>
//The main select statement which will create the grant statements. 


**spool off**<br>
//This has turned of the spool so that below lines will go not go inside the file.
**@/home/oracle/nik_privs.sql**<br>
//Then we execute the file which will execute the grant statements inside the file. 
**set heading on**<br>
**set feedback on**<br>
//We again turn on the heading and feedback which we turned off the purpose of the script execution. 
**set echo on**


### Grant scripts object privilege:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/033a7685-227a-4916-a69c-bd770a82bf06" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/96e959c1-f910-4417-b646-0893cdde873c" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/27ce5dd1-1bc5-417d-8816-937dffa705ff" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/364da4cc-f0b4-4e79-aec8-76db8dc2809e" />
 

### Grant script system privilege:

**set heading off**<br>
**set feedback off**<br>
**set echo off**<br>
**spool /home/oracle/grant_revoke_temp.sql**<br>
**select 'grant '||privilege||' to &user;' from dba_sys_privs where lower(grantee) like '&another_user';**
**spool off**<br>
**@/home/oracle/grant_revoke_temp.sql**<br>
**set heading on**<br>
**set feedback on**<br>
                `
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/74156118-c931-4086-aae5-1e6341550eca" />

### Grant script for both system and object privilege together:

Since we can't write single grant statement for both system and object privilege we just have to write 2 grant statements in a single script for this. 

**set heading off**<br>
**set feedback off**<br>
**set echo off**<br>
**spool /home/oracle/grant_revoke_temp.sql**
**select 'grant '||privilege||' to &user;' from dba_sys_privs where lower(grantee) like '&another_user_for_system_privilege';**<br>
**spool off**<br>
**@/home/oracle/grant_revoke_temp.sql**<br>

**spool /home/oracle/grant_revoke_temp.sql**<br>
**select 'grant insert, select, update, delete on '||owner||'.'||object_name||' to &user;' from dba_objects where lower(owner) like '&owner_for_object_privilege' and lower(object_type) like 'table';**<br>
**spool off**<br>
**@/home/oracle/grant_revoke_temp.sql**<br>
**set heading on**<br>
**set feedback on**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/810a49cd-4afd-42c3-a6b2-1611966c6cdf" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/aa90af21-822a-455d-ace5-e111408cd6d9" />



                `
### Revoke script for both system and object privilege:

**set heading off**<br>
**set feedback off**<br>
**set echo off**<br>
**spool /home/oracle/grant_revoke_temp.sql**<br>
**select 'revoke '||privilege||' on '||owner||'.'||table_name||' from &user_revoke_object_privileges;' from dba_tab_privs where lower(grantee) like '&user';**<br>
**spool off**<br>
**@/home/oracle/grant_revoke_temp.sql**<br>

**spool /home/oracle/grant_revoke_temp.sql**<br>
**select 'revoke '||privilege||' from &user;' from dba_sys_privs where lower(grantee) like '&user_revoke_system_privileges';**<br>
**spool off**<br>
**@/home/oracle/grant_revoke_temp.sql**<br>
**set heading on**<br>
**set feedback on**<br>

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ba41eea3-38f4-4485-a00a-7d99d177c3c5" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/885f6147-2017-4ff5-917c-93670f3fa742" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cf5ef616-7685-4d09-8b2a-c160b448acee" />



***

# Role

Now in an industry there are millions of users so of course we can't always run the grant statements or even the grant or revoke script everytime. For that there is a concept called role. 

Like for example sysdba is a role. We can create roles like we can create users

### Creating a role:

**Create role newbie_hr;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4b569b9c-815c-42cd-bbc7-0ea804f1314e" />

### Granting the role privileges:

We can then grant privileges both system and object to a role. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/02759a36-9b46-443a-9c08-54d4b212def0" />

The process to granting privileges is same for both users and roles.

**grant select, insert on hr.employees to rolename;**

**grant create session to newbie_hr;**

Lets give the role newbie hr just the select privileges to the hr tables as its a role for newbies. We can the run the grant_select.sql script which we created just for granting select privilege. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/603af8b1-8d22-4fff-8db3-15cca12b6fc2" />

### View for roles:

**desc role_tab_privs**

This view shows the details of each role. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2a016e53-2ef8-499f-9adb-78885581659b" />


The after that we can grant the role to an user which in turn will that user all the privileges associated with that role. 

**grant rolename to agnivo;**

Like at first user agnivo has no privileges not even for looging in. 
After granting the role the user agnivo automatically get those privileges associated with that role. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0c51dba4-0466-4bb6-a37c-27f738efa78e" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/36f4cc77-1b0e-4c20-a099-be563c032bfd" />


**We can assisgn one role to another role.**

### Droping a role:

**Drop role newbie_hr;**

