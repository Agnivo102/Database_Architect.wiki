# Patching practical:

Lets use SSH to do the practical as won't get direct VM access to do it in industry. We using MobiXterm(simillar to putty) to connect to our Oracle Linux using SSH.

<img width="1267" height="890" alt="image" src="https://github.com/user-attachments/assets/642c270b-fafd-427f-b04d-6d1eddd252f2" />

## Step 1: Pre-requisites:

### ====== See what are the patches already present in the Database servers (Current patch status)

***

select banner, banner_full, banner_legacy from v$version;

<img width="1446" height="167" alt="image" src="https://github.com/user-attachments/assets/b2f433f0-9e50-4c9d-a4bd-637a6af5d29e" />

***

<img width="747" height="102" alt="image" src="https://github.com/user-attachments/assets/9fbc9062-b8f9-409c-9f84-0c59d905b060" />

***

select instance_name, host_name, version, version_full from v$instance;

<img width="872" height="107" alt="image" src="https://github.com/user-attachments/assets/d7c24643-a172-488d-9cfd-72d6f193f2c1" />

***
Capture all the Logs because all of that we have to share with the stakeholders.

### ====== Download the patch, the opatch file

Downloaded the opatch file from My oracle support portal. (p33859214_190000_Linux-x86-64.zip)

### ====== Download the utility tool, even it it present we still have to download the new version of tool to download as that is required as stated above.

Downloaded the OPatch utility tool from My oracle support portal. (p6880880_190000_Linux-x86-64.zip)
 
====== Unzip the patch
====== Unzip OPatch utility tool. 

Done

====== Ownership to respective directories. 

====== Database status

select name, db_unique_name, open_mode, database_role, log_mode, flashback_on from v$database;

***

<img width="1140" height="112" alt="image" src="https://github.com/user-attachments/assets/84d3eab7-a6b2-4162-a3a1-35cc64e0b7c2" />

***

select instance_name, status, database_status, startup_time from v$instance;

***

<img width="831" height="120" alt="image" src="https://github.com/user-attachments/assets/8682cb86-2937-478e-80d1-30e7a4e5ff87" />


====== Force logging
====== Check invalid objects
====== Revalidate the invalid objects
====== Purge recycle bin
***
