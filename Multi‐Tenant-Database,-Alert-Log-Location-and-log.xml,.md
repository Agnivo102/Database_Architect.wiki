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

The template pdb pdbseed's id is 2. All the pluggable databases's which will be used to contain transactional data and do transactions will have their id start from 3, and these id's will be used by the system to differentiate which sql statements belongs to what plug gable database's user, and what redo log and archive log entry belong to what pluggable as multi-tenant architecture use the same archive and redo log and control file.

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

# User Management in Multi-tenant:

We already know this, just for rehearsing:

For Local User specific to a pdb:

For details see this : https://github.com/Agnivo102/Database_Architect/wiki/55.-Container-Database,-Pluggable-Database-practicals(show-the-PDBs,-open-PDB,-close-PDB,-CDB-name,-change-session-to-PDB,-restricted-mode,-change-name-of-a-PDB,-unplug-a-PDB,-drrop-a-PDB,-commn-user,-specific-user-of-a-PDB)