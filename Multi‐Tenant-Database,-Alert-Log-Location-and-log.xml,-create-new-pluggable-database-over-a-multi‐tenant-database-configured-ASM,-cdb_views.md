# Differentiate between multi-tenant and standalone database:

In a server there are many databases, we can't remember which is which. So we need to  differentiate them. We can do this by using **show pdbs**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d9823169-fa28-4eaf-89a7-d4befbaabb21" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b76450b1-1086-4695-966f-93c688c881f9" />

***

First one is a multi-tenant database, and it showed output with show pdbs, the second one is a standalone database and it didn't show any output. We can use this to differentiate them.

# Find alert log from database prompt if we don't have access to the /u01:

There is a view v$diag_info, we can view the file from here.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f8a4d0fd-c0e2-437d-900b-0bf9a9a571c1" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9bd9effb-12da-4605-bf2f-7792b4803d0e" />

***

See inside here /u01/app/oracle/diag/rdbms/super/super/alert (Diag Alert) inside the view. Here is:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e3691945-6d82-4cbf-8507-53d757d336b4" />

***

See there is a log.xml file, this file captures all the logs generated in the database, like the trace files, alert log files all the logs are saved in this.This file is used by oracle engineers, like whenever there is an issue and we can't fix this by ourselves we will go to oracle taking the problem as this is their software, their engineers will ask for this file. The have a program which takes this xml file and convert into plain text for humans to read easily. Using these tools and the text and many other internal software which will also give the solution, they fix the problem quickly. 

The alert log we use is present in Diag Trace value. 

# Container Ids:

The container and every plug-gable databases has an id. The main container's id is 1 and its name is cdb$root.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d67ac77e-da60-429b-bbaa-9c742353db4a" />

***

The template pdb pdb$seed's id is 2. All the pluggable databases's which will be used to contain transactional data and do transactions will have their id start from 3, and these id's will be used by the system to differentiate which sql statements belongs to what plug gable database's user, and what redo log and archive log entry belong to what pluggable as multi-tenant architecture use the same archive and redo log and control file.

We have already explained all this. See this properly. https://github.com/Agnivo102/Database_Architect/wiki/51.-Multi-Tenant-Database

# Another way to start and stop pluggable database:

We know we can use this to stop a pluggable database:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/00295a42-8720-43a1-b7ab-81af4641932f" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f609e09d-bd13-4bfb-bcb7-96d4026a653d" />

***

Another way is to:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/862a982c-2776-46ff-adae-c5666118c6f7" />

***

Just go inside the pdb and use normal startup and shutdown. 


# New Pluggable database creation on a Multi-Tenant database configured over ASM:

We know to create a new pluggable database the command is:
create pluggable database db_name admin user user_name identified by user_password file_name_convert = ('template_pluggable_database_datafile_locations','new_pluggable_database_datafile_locations');

Or:

create pluggable database marketing admin user market identified by marketpassword file_name_convert = ('/u01/app/oracle/oradata/SUPER/PDB$SEED/','/u01/app/oracle/oradata/SUPER/MARKETING/');

We would have to manually give the whole location to the template plug-gable database and to the new plug-gable database location as we know. But for ASM we know we only have to give the disk group name, and it will be enough. So:

Command:
create pluggable database marketing admin user market identified by marketpassword file_name_convert = ('+DATA','+DATA');

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bf0640d8-df1d-46be-945d-c0600ee85bf6" />

# Container Database specific views:

### cdb_users

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f83e590b-b98f-4010-b87b-2d1ef93fc8e3" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ad476252-88cc-4a78-b398-daf4fdfa8c0f" />

***

We know there is are dba_users, and many dba_ views. Those view exists for cdb_ too like cdb_data_files, cdb_tablespaces, cdb_temp_files, cdb_sys_privs, cdb_tab_privs and others etc.

***

select username, account_status, con_id, common from cdb_users;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/191e4c4b-c979-49d8-9015-459a7813c85e" />

# User Management in Multi-tenant:

We already know this, just for rehearsing:

### For Local User specific to a pdb: The commands we normally uses: create user u1 identified by password;

### For common user for all pluggable databases: create user c##u1 identified by password; //Just by giving c## it will be become a common user, without c## common user will not be created and show error.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6f7bb5fc-1a94-4a99-b895-fad86c52660a" />

***

For details see this : https://github.com/Agnivo102/Database_Architect/wiki/55.-Container-Database,-Pluggable-Database-practicals(show-the-PDBs,-open-PDB,-close-PDB,-CDB-name,-change-session-to-PDB,-restricted-mode,-change-name-of-a-PDB,-unplug-a-PDB,-drrop-a-PDB,-commn-user,-specific-user-of-a-PDB)

## Instead lets do an experiment.Lets create a common user in cdb when the pdb is not started and see if the user got created in that pdb or not.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c103c697-093e-4106-bc1b-4f0362a2d19f" />

***

See it is showing created. But lets check from cdb_user's view. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9c882807-a0a4-45c2-967e-e44686b6ac8a" />

***

Only 1 is showing. Lets try again:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/10886adf-1395-4c77-82e5-276614bea50a" />

***

There are 3 PDBS, all closed. I created an user even added container=all (sometimes in certain scenarios, the common user will not be created in all of them by just normally, but if we add container=all of them will be created always)

This shows the the common user wasn't get replicated in all of them. Lets open all of them and do again

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f1c35be0-66df-483d-bb31-45caca9c6724" />

***

See this time it added the users in all the con ids. 

## Privilege Management in Multi-Tenant Database:

See the system and object privileges of a common user in cdb using cdb views.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ce99d91d-7035-43b5-8459-5eb0bbeb7b5b" />

***

Now see one thing, c##tr2 is a common user existing in all the pdbs. But the create session privilege is only showing in container 1 or cdb$root. Because we have granted the create session system privilege in cdb only not on pdbs.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/75fd6ec7-7076-445e-b314-70ec29865b82" />

***

Now we go to pdb hr and grant the session, then we use the view cdb_users from the pdb and only see the pdb specific data as only pdb specific data can be viewed from a pdb. Now we go in to the cdb again and this time we see that create sesison privilege for c##tr2 user is present in the main container database and the pluggable database hr as in those databases we have granted the privilege. This privilege is not present in others. We need to grant privileges manually and separately to the pdb's we want.

We can give a privilege to a common user to all the pdbs together by adding container=all. grant create table to c##tr2 container=all;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/23140d9d-82c0-4356-b515-c80ffdde57e4" />

***

See the create table privileges has come for all the pdbs for the c##tr2 user by running one command. And see the INH column or Inherited column saying yes 
