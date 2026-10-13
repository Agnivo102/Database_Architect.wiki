# Patching practical:

Lets use SSH to do the practical as won't get direct VM access to do it in industry. We using MobiXterm(simillar to putty) to connect to our Oracle Linux using SSH.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/642c270b-fafd-427f-b04d-6d1eddd252f2" />

***

After the patching these will change the version. 

## Step 1: Pre-requisites:

### 1. See what are the patches already present in the Database servers (Current patch status)

select banner, banner_full, banner_legacy from v$version;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b2f433f0-9e50-4c9d-a4bd-637a6af5d29e" />

***

select instance_name, host_name, version, version_full from v$instance;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d7c24643-a172-488d-9cfd-72d6f193f2c1" />

***

Capture all the Logs because all of that we have to share with the stakeholders.

### 2. Download the patch, the opatch file

Downloaded the opatch file from My oracle support portal. (p33859214_190000_Linux-x86-64.zip)

### 3. Download the utility tool, even it it present we still have to download the new version of tool to download as that is required as stated above.

Downloaded the OPatch utility tool from My oracle support portal. (p6880880_190000_Linux-x86-64.zip)
 
### 4. Unzip the patch
### 5. Unzip OPatch utility tool. 

We will do this 2 later. 

### 3: Ownership to respective directories. 

We have to change the file and directory ownership to oracle user as required.

### 4: Database status

select name, db_unique_name, open_mode, database_role, log_mode, flashback_on from v$database;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/84d3eab7-a6b2-4162-a3a1-35cc64e0b7c2" />

***

select instance_name, status, database_status, startup_time from v$instance;

If an interviewer asks can you say when the database last restarted. There is a  startup_time column in the v$instance view. We can check that from there. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8682cb86-2937-478e-80d1-30e7a4e5ff87" />


### 5. Force logging


### 6. Check invalid objects

An invalid object is something created in the database that we can’t use and has become stale. It serves no real purpose, just taking up space and affecting other resources. An example an index, index is something we use to find data in a table quickly (like in a 1000 page book, we can check the index in the first page to find the page number of the chapter we need quickly), if the index become invalid, we won't be able to use it and resort to do a full table scan, on that scenario we have to validate the index so that we can use it again.Objects can become invalid for various reasons, such as migrations, data corruption, or similar naming conventions.

During database upgrades, deployments, and patching activities, invalid objects can appear and affect database performance. That’s why it’s crucial to identify any invalid objects in the database before we start the patching. 

select owner, object_type, count(*) as invalid_count from dba_objects where status = 'INVALID' group by owner, object_type order by owner, object_type;

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d185adba-6d62-4f91-a1eb-8b85d1bbc547" />

***

There is no rows because currently there is no invalid objects in our database, if there was any invalid object then there will be output with this select statement. 

### 7. Revalidate the invalid objects

If there were any invalid objects then we have to validate it. There is a created PLSQL script which we have to run utlrp.sql inside oracle home/rdbms/admin.

@/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/utlrp.sql or @?/rdbms/admin/utlrp.sql (as inside sql prompt ? means oracle home location)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/66bd7383-2c4a-486c-b2f8-fbe8e28504e9" />


### 8. Purge recycle bin

Like in windows there is a thing called recycle bin, where if we delete something it will go there first, and we can restore from there. In database there is also a recycle bin. 

Like you have deleeted some objects from the database like an index, a table etc, now during performing some migrations, some patching activities etc, its bette to stay in the safer side so that there is no impact like those things getting restored. So its better to purge anything in the recycle bin first. 

purge recyclebin;
 
***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5d87ea4f-37b7-465b-b585-b68c59e2a504" />

### 9. Inside the opatch file there is a readme file, see that properly, everything is written inside all the things we need to do to apply this patch:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/519bf9e8-9334-45b1-a9e0-8fdf4ed1666e" />
 
### 10. Inside the main readme.html:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c095d080-d056-408c-a38d-f2a300abb805" />

See it said to unzip the patch inside the ORACLE Home directory and verify the structure. See the structure written inside the readme is same there. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/adae9ca3-2c37-48ac-bcee-c267a6a25a61" />
 
***

Then it said to look into the component specific readme inside 33803476 and 33808367. All the necessary commands are written there, and if the commmand are given in $ prompt consider it has be triggered by oracle user, and if # prompt then by the root user.

### 11. Inside the 33803476 component readme:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/28b89f86-7c08-4fea-9bc0-1c6256ecef53" />
 
***

It is written that we need 12.2.0.1.29 OPatch utility release version for installing this patch. Se lets see the current OPatch utility tool version inside out database server. Use ./opatch lsinventory | grep desc or ./opatch version to see that.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9fbc9062-b8f9-409c-9f84-0c59d905b060" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cdf0321c-02c3-43f5-9cb1-b583a93addf9" />

***

Our database serve has 12.2.0.1.17 version and we need 12.2.0.1.29. So we need to put the new version of OPatch utility tool in our database server. 

### 12. Upgrade the OPatch Utility tool:

Current we already a version in our DB Servers. We will take a backup of it and not delete it. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8131e51d-fcf4-49a7-b43e-58b04bf802f5" />

***

We changed the name of the file to backup and current date so that we can recognize when we did it. Thats it. Now we have to unzip the new OPatch utility tool here.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/47007f4a-624b-4625-b031-a98ac62e97a4" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2a1bfaab-8aac-46df-910d-85a7910df267" />

***

See the OPatch utility has been upgraded to  12.2.0.1.30. Now we can use that to install the new patch.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/775ec997-5c57-435b-8073-ac7449446ae6" />

### 13. Validate the oracle Inventory:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fbef1693-43eb-4fc8-9b9e-5a467814d3d8" />

***

According to the readme the next step is to validate the oracle inventory. We will check whether our software s are in sink or not, whether the binary files, all the inventory files are in sink or not. To validate the inventory of the OPatch utility, whether it is successfully upgraded or not if yes then while applying the patch whether it will work or not

$ORACLE_HOME/OPatch/opatch lsinventory -detail -oh $ORACLE_HOME

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ec4246c7-02ae-4440-aed0-effda071dfcc" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/00d3d0fb-5834-40d9-986f-31c9851c1359" />

***

This check shows the result as success (OPatch succeded), if it was failure then we will have to look into it and correct this. To correct this, download the OPatch utility tool again and unzip again. 

### 14. Download and Unzip the Patch
To apply the patch, it must be accessible from all nodes in the Oracle cluster. Download the patch and unzip it to a shared location. This directory must be empty and cannot be /tmp. Additionally, the directory should have read permission for the ORA_INSTALL group.

 Create a new directory, with no file inside it, and unzip the file in it. All tbe oracle users must have read write access on that directory.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c55efb3f-0f07-422e-8ce3-8b469efcf717" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b25c7fe4-2479-43cc-9438-a0f2b0b9beea" />

***

We have changed the owner to oracle user. 

### 15. Run OPatch Conflict Check:

The next step is checking whether the OPatch utility is compatible to apply this patch or not. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de005f13-4798-4d22-89a0-14ce2f4e48d0" />

***

Every command is writtem here. Now for database with ASM configured we need to run the grid home user command. As we dont have ASM we will need to run the commands of oracle home user. 

Command: $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/patch/33859214/33803476/33806152

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5be7570d-88df-4dc9-b64b-df80ff19184a" />

***

$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/patch/33859214/33803476/33815596

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5b8810d7-85a2-4d36-9f75-7a7094014d01" />
