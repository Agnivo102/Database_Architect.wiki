# Cloning a database to a different server in real time:

## Step 1:

Connect 2 servers in network.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9ecbc664-fa34-4182-99f0-4821a0e49b5b" />
 

## Step 2:

Create a listener and a tnsname in the database. Then send the tnsname file to the different server and check whether its ok or not using tnsping command.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/53ba772f-7839-4305-b806-1fe48ce1121b" />

## Step 3:

Put the new database sid in oratab file to create an environment with it.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/15881f53-78c5-45f7-85c0-46077ff114d1" />

## Step 4: 

Create a password file. Remember that the database which we will duplicate and the new database in the other machine has to have same sys user password. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6a7b0201-bd47-4376-ad20-4386ee878e64" />

## Step 5:

Create a pfile for the new database with only **(*.db_name='dev')** this line.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/804a0d33-c32d-4dfc-bc86-4c872b66db4a" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fda068a0-a7f0-4e53-b71d-b04bd74a2413" />

## Step 6:

Create the directory structure for control file, data files, log files and audit dump files in the new server from the pfile. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ff75d193-3197-468c-8a69-4222bb78341e" />

Oops there was some error. Create the directory structure with the new database name not the old name.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6790bded-0443-4810-b2bb-fe51f2cf6a53" />


## Step 7:

Now start the new database in nomount state. And lets again check the tnsname listener connection name connection.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c0a3e1eb-71e4-47d8-9e70-de8362141964" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7ad07544-fc03-4b9c-a5ed-3925eac107f4" />

## Step 8:

Now connect to RMAN tool with this command **rman target sys/oracle@tnsnew auxiliary sys/oracle**. This connect both the database at the same time.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6ea3d718-f6cb-456a-9087-4663fe842878" />




## Step 9: Now run this Duplication Script:

**run**<br>
**{**<br>
**duplicate database to dev from active database**<br>
**spfile**<br>
**parameter_value_convert=('production','dev')**<br>
**set db_file_name_convert='/u01/app/oracle/oradata/PRODUCTION/','/u01/app/oracle/oradata/DEV/'**<br>
**set log_file_name_convert='/u01/app/oracle/oradata/PRODUTION/','/u01/app/oracle/oradata/DEV/'**<br>
**set control_files='/u01/app/oracle/oradata/DEV/control01.ctl','/u01/app/oracle/fast_recovery_area/DEV/control02.ctl'**<br>
**set db_name='dev'**<br>
**NOFILENAMECHECK;**<br>
**}**<br>

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/feda5b9f-4da0-4c4a-bd01-0a955d355304" />

## Step 10: This will copy the database into new server. 


***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/384f9c87-6bcb-42bc-9603-ecec3f0dd457" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c562ec5d-73ba-4872-9613-c6bf2e5683ef" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a62dc670-8e46-42f4-ad5b-b463ebd750d5" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f78fe509-643a-4146-a63b-847721dd69bd" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4d09590b-7cae-4ad6-9db9-651d8aff05fa" />

## Finish: See now we can open the database. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/07102904-5006-4be0-ae39-78ae2f0de3ae" />

## Explanation of the script:

**run**<br>
**{**<br>
**duplicate database to dev from active database**<br>
: Duplicates the database to the new database which is currently inactive feom the active running database.<br>
**spfile**<br>
: This tell to copy the spfile from the active database. <br>
**parameter_value_convert=('production','dev')**<br>
:As we are changing the database name in its clone.<br>
**set db_file_name_convert='/u01/app/oracle/oradata/PRODUCTION/','/u01/app/oracle/oradata/DEV/'**<br>
: As we need to change the location adress of the data files. By the way all these locations in the script all have to be created beforehand.<br>
**set log_file_name_convert='/u01/app/oracle/oradata/PRODUTION/','/u01/app/oracle/oradata/DEV/'**<br>
: This is for changing the location of redo log files. <br>
**set control_files='/u01/app/oracle/oradata/DEV/control01.ctl','/u01/app/oracle/fast_recovery_area/DEV/control02.ctl'**<br>
: This creates the control files itself again for the cloned database. <br>
**set db_name='dev'**<br>
: Sets the name of the new database. <br>
**NOFILENAMECHECK;**<br>
: As we are changing the names of the database this line forces the process to not check any file names during the duplication. 
**}**<br>

**Also Improtant thing. The active database has to be in archive log mode for the duplication to work.**