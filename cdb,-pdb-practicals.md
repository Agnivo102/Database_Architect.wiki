# Show the existing pdbs in the cdb

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a90cdd8c-366c-4115-a460-ba395043b815" />


# Open a pdb:

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5f415d70-b6fb-4774-881a-16f7629c6683" />


# To see the cdb name:
 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0a4ebf8b-7cea-4f11-b9a8-60e7ab3cf851" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7ab2d037-19e3-40c3-a890-7069234d7a3e" />


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0d5e0c8f-afaa-41e9-9f69-8c65305185c0" />

 
# The data files of the CDB and PDB:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5541cefc-21fb-4487-8721-ecf541ed4054" />

 
# See pdb, the pluggable database we created at first is a directory here along with the pdbseed which is the template pluggable database. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5438f871-e2a1-4311-af1e-7a0ab0f9bfd7" />

 
# See this is the data files of the non-template pluggable database which we just created and the template pluggable database. 
To login to pdb.
 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/56c98f12-a6a8-459c-91bf-2fd9ff7f3535" />

# From inside a pluggable database we can only see the current pdb name not the others.
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6be901ab-453c-4b6a-a38f-1cc035369200" />

# Return to the cdb
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/682ae63c-975f-4a69-bd4d-97a878f69f5d" />

Se we can now see the other one. 

# Create a new pdb:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/41823da7-03e5-468f-b4fb-e3343a281c2b" />

 
**File name convert and the ‘/u01/app/oracle/oradata/SUPER/pdbseed/’, ‘/u01/app/oracle/oradata/SUPER/marketing/’)**
**Is because the system needs to use a template to make the datafiles for the new pluggable database, and pdbseed is that template which is used to create the new pluggable database. See the new pdb is created.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e9492439-6c41-460a-9c28-e1926f29a2d2" />

 
# Close a pdb:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ec647391-93d0-4acb-bc8d-e5dd9fd753de" />

 
# To open all pdb at once:

Alter pluggable database all open; 
If specify the name the that specific pdb will open. 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/29f3bf40-7c04-4961-8fa1-6ea3c86a2b2b" />


# To close all of them at once. 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2ef199ad-2a47-403e-8ed3-0427663e1573" />

To close a pluggable database (clone means the users, objects and data inside will be copied.

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6296771b-ebe6-43c2-b05f-f0ea8ee5469b" />


See this time instead of using pdbseed inside the file name convert (‘/u01/app/oracle/oradata/SUPER/pdbseed/’) we used pluggable database marketing  directly (‘/u01/app/oracle/oradata/SUPER/marketing/’) datafiles as the template to create the clone. 

To change the name of a pluggable datanase:
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2c5ef4fc-cd56-4f10-ad73-736e6783b0cc" />

See this is not allowed from outside the pdb. So lets enter it.
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b0287cd4-8156-4d07-941e-75d91d07b600" />

See now we enter there this is showing. 
Restricted mode means only dba can login, no other user can login. To change the name of a pluggable database, first we need no other user logged in to the database (like in windows we can’t rename a file which is already open, we need to close the file to rename it), so we need to open the database in restricted mode to do not allow any other user that time. 

Alter pluggable database marketing open restricted;
Alter session set container=marketing;
Alter pluggable database marketing rename global_name to mrk;
First we closed, it, then open in restricted mode, the change the name
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0817f113-2a81-4f1a-adbd-9494f1e6441d" />

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c4b2bfc5-5ed0-464f-909e-c35a04c574c8" />


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f4ad6440-7d94-40fa-a800-4b3bd994dfcd" />


# To unplug a pluggable database:

Alter pluggable database sales unplug into ‘/u01/sales.xml’;
 
We can’t unplug a pluggable database if its open.

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b8b25fa2-edaa-416c-a778-2a42f9a1f0bf" />

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a6242cb1-271e-47d8-ac27-d16d2048d47c" />

With the show pdbs we can still see the sl pdb which we just unplugged, but if we restart the CDB then this will be gone. We can see the current status of the pdbs using the dba_pdbs view. 
 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/17404cdd-bdb7-40e5-97ed-41606d3df843" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3580211c-f39d-49a2-9fc5-54ac0e87d356" />

# Common user:

An user who will exist in all the pdbs and will be able to login to all the pdbs. 
Create user c##john identified by oracle container=all;

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0b807df6-3eb0-41cb-9bdc-c59e50dd153c" />
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/808a50f1-95dc-4b49-886c-36091f2a7a92" />

 
See c##din is present in marketing, pdb both. 

Also the user present in the CDB too. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ff92b6b8-d0de-4bdb-8582-a866b299c6da" />

Also we can’t open or close a pdb from another pdb. 
 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d926c8e4-29a7-4ce2-a86c-b27cd31dbf0f" />
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/35adfb11-5fbe-42ea-9ffe-bf4d8a5219e5" />


# To create an user specific to a pdb;
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4bb0b363-aad6-4948-9262-052573aebe96" />


See we created the user market in marketing pdb and it is present there, then move to the pdb pluggable database, and it is not present there. 

That user is also not present in the CDB. It is only for the marketing pdb specifically where it was created. 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7e4685b5-0bce-4708-80be-ed81f0eb6ea3" />


# To drop a pluggable database:

Drop pluggable database marketing;

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ece4d915-b3a6-4938-855f-28d08f0d72b4" />


 We closed it. But see, we cannot drop a pluggable database which is already plugged. We need to unplug it first. 
 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4554a41c-d8af-4901-8a81-ac149d464c9e" />

Lets drop the sl pluggable database which we already unplugged it. 

 
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c29ea168-8b7a-451f-9fe1-af01b0f0ba4f" />

See it is dropped. 

