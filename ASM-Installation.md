# ASM Installation:

## High Levels steps to install a Grid or ASM Database installation and how it is different from Normal database installation:

### Normal DB Intallation:

1. VM Creation
2. OS Installation 7.9|9.5
3. DB Software installation 19c
4. DB Creation

### ASM:

1. VM Creatipn
2. OS Installation 7.9|9.5
3. Creation of disks & diskgroup
4. Disk partition
5. Grid software(GI)/ASM Installation
6. DB Software installation 19c
7. DB Creation

## Step 1: Do the pre-requisites after creating VM and OS Installation.

### 1.1: Login as root and run : yum install -y oracle-database-preinstall-19c. We know yum is just a central Linux repository in internet which contains software in encrypted form so that we always get the genuine thing. So we are downloading the kernal changes and pre-requisites required to run the ASM Database like we did before when installing database. 

<img width="1886" height="885" alt="image" src="https://github.com/user-attachments/assets/06be8134-9d0a-457b-940e-0dea88e767e4" />

### 1.2: That was just the database installation pre-requisite which we did before. For ASM we need to install this separately: Run yum install -y oracleasm*

<img width="1612" height="820" alt="image" src="https://github.com/user-attachments/assets/91b77b51-b9f1-4569-90d8-eb9184a669d9" />

Run yum install -y kmod-oracleasm*: This is just a package to manage and monitor the storage devices, when we add a file in ASM, it will help manage and monitor the things. 

<img width="1900" height="747" alt="image" src="https://github.com/user-attachments/assets/e29a60e7-1989-499a-ab1e-5321cccf4208" />

#### Note: A small note, to see or current OS installed use cat /etc/os-release.

<img width="592" height="482" alt="image" src="https://github.com/user-attachments/assets/062856ff-3882-47b3-a32f-7d034796bad4" />

#### Note 2: To check the current version of kernel use uname -r

<img width="427" height="50" alt="image" src="https://github.com/user-attachments/assets/b3a25f44-6e59-41cd-bd9a-21e98be91c90" />

#### Note 3: To check the current packages installed in our OS based on a name use rmp -qa | grep name

<img width="662" height="82" alt="image" src="https://github.com/user-attachments/assets/501d4aa6-f71d-4c10-bd1a-91eb3a3e6de7" />

### 1.3: Add the ASM user and user groups.

groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin

These numbers are all specific permission for this groups. We need them like this. Also remember that downloading a pre-requisite package install all the user and user groups required automatically, but their permission will be different, so need to this manual step.

<img width="617" height="110" alt="image" src="https://github.com/user-attachments/assets/cd3527de-06a6-4910-bce6-e6824a743717" />

### 1.4: Add asmdba as a secondary group to oracle user.

usermod -a -G asmdba oracle

<img width="620" height="50" alt="image" src="https://github.com/user-attachments/assets/93db0cf8-c48e-462e-a034-6d2b0ec19fc8" />

### 1.5: Add a grid user. Just like oracle user is the OS super user for oracle database, grid user is the super user for oracle ASM. Activities for database prompt use oracle user, for activities in oracle ASM use grid user

useradd -u 54331 -g oinstall -G dba, asmdba, asmoper, asmadmin, racdba, grid 

<img width="1205" height="57" alt="image" src="https://github.com/user-attachments/assets/85ccd1ae-4742-4ca1-8fbb-0cb24a447783" />

### 1.6: Change the password of the grid user.

<img width="722" height="181" alt="image" src="https://github.com/user-attachments/assets/5c55b3f1-7d05-4121-b747-66ba5ceb2cd4" />

### 1.7: Create the directories for the database installation.

For Oracle home database without ASM:

These are the normal things we know. But remember one things, in prganization this location of Oracle Home and Oracle base will be completely different than this, some organization /u01 will be /opt or /u03, check the oratab file to know the Oracle home location, this generic location we use is not default. We can change it according to the requirement. 
<pre>
mkdir -p /u01/app/oracle
mkdir -p /u01/app/oracle/product/19/db
chown -R oracle:oinstall /u01
</pre>
<img width="782" height="122" alt="image" src="https://github.com/user-attachments/assets/47bd192c-0948-4189-88d1-3d27868d44e9" />

For ASM: For ASM and grid we also have to make them separate from without ASM
<pre>
mkdir -p /u01/app/grid/product/19/grid
chown -R grid:oinstall /u01/app/grid      //For ASM Binaries make grid user the owner.
chmod -R 755 /u01      //Inside u01 directory whose owner is oracle user, the grid directory inside u01, app , its owner will be grid. 
</pre>
<img width="781" height="102" alt="image" src="https://github.com/user-attachments/assets/e9c1ef09-2fc9-4aa4-9cae-02728797177c" />

## Step 2: Configure Oracle ASM. Run: oracleasm configure -i
This configure the Oracle ASM, or set up the Filesystem like mkfs.xfs which configures a Logical Volume to work with XFS Filesystem, this will make the storage 

<img width="952" height="265" alt="image" src="https://github.com/user-attachments/assets/f047f3e4-fa72-43aa-ad50-3b66b37d69ba" />

There will be certain questions here which will detarmine this things: Default user to own the driver interface this means which user will manage the ASM Filesystem. The answer will be grid user. 

<img width="952" height="307" alt="image" src="https://github.com/user-attachments/assets/5408e567-d2b1-453f-8005-db755b77d3bb" />

Default group to own the driver interface this means which user group will manage the ASM Filesystem. The answer will be oinstall user group as it makes sense, both oracle user and grid user falls under oinstall user group. 

<img width="924" height="327" alt="image" src="https://github.com/user-attachments/assets/04d45a56-acef-443e-934d-fda9cdc08956" />

Start Oracle ASM library driver on boot (y/n) [n] means

<img width="907" height="412" alt="image" src="https://github.com/user-attachments/assets/2445933d-620b-48ec-946a-d786156e8d86" />

## Step 3: Load/ Initiate Oracle ASM. Run:
<pre>
oracleasm init
OR
sync
shutdown -r now
</pre>
This oracleasm init means it will do the changes in the OS Kernel Layer. Then you need to restart the OS like to make some changes reflect in the database we need to restart the database we need to reatart the OS too here, to reflect the changes made on the OS. Either run the 1st command or the bottom 2 commands. The 2nd option will restart the VM entirely and will take a large time. So run oracleasm init, will do this without restarting the entire VM.  

<img width="752" height="152" alt="image" src="https://github.com/user-attachments/assets/50593d9b-bc9e-4c82-b565-173b9fcb7c88" />

After this shutdown the VM using init 0.

## Step 4: Now up until now we were storing the database binary files in dev-mapper-ol-root Logical Volume which is mounted on the / mount point, this is the place which contain the OS files itself required to run the OS, and we were storing our application files inside the OS controlled space. We need to put database files inside separate external storage now. So add new storage in our VM.

Follow the same step we did before. Then start the VM again.

## Step 5: Again login as root user to format the newly added disk for getting used by ASM, previously we let our OS take the extra space, now we will give it to ASM to use. Check the server uptime when it is started. 

<pre>
[root@localhost ~]# uptime
 19:54:19 up 4 min,  2 users,  load average: 0.29, 0.63, 0.33
[root@localhost ~]# 
</pre>

Now see the available disks to our OS using fdisk -l

<img width="974" height="746" alt="image" src="https://github.com/user-attachments/assets/6647a004-1238-46cd-baf6-c3ba8d12cbb6" />
 
See /dev/sdb/ sdb(or storage device b) is our newly added disk. 

## Step 6: Now I want to divide this 20 GB disk into 2 parts of 10 GB each, into sdb1 and sdb2. Use fdisk /dev/sdb

<img width="872" height="802" alt="image" src="https://github.com/user-attachments/assets/e8f8a07e-3212-4873-b545-cab5651b91b2" />



