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

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/06be8134-9d0a-457b-940e-0dea88e767e4" />

### 1.2: That was just the database installation pre-requisite which we did before. For ASM we need to install this separately: Run yum install -y oracleasm*

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/91b77b51-b9f1-4569-90d8-eb9184a669d9" />

***

Run yum install -y kmod-oracleasm*: This is just a package to manage and monitor the storage devices, when we add a file in ASM, it will help manage and monitor the things. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e29a60e7-1989-499a-ab1e-5321cccf4208" />

#### Note: A small note, to see or current OS installed use cat /etc/os-release.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/062856ff-3882-47b3-a32f-7d034796bad4" />

#### Note 2: To check the current version of kernel use uname -r

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b3a25f44-6e59-41cd-bd9a-21e98be91c90" />

#### Note 3: To check the current packages installed in our OS based on a name use rmp -qa | grep name

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/501d4aa6-f71d-4c10-bd1a-91eb3a3e6de7" />

### 1.3: Add the ASM user and user groups.

groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin

These numbers are all specific permission for this groups. We need them like this. Also remember that downloading a pre-requisite package install all the user and user groups required automatically, but their permission will be different, so need to this manual step.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cd3527de-06a6-4910-bce6-e6824a743717" />

### 1.4: Add asmdba as a secondary group to oracle user.

usermod -a -G asmdba oracle

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/93db0cf8-c48e-462e-a034-6d2b0ec19fc8" />

### 1.5: Add a grid user. Just like oracle user is the OS super user for oracle database, grid user is the super user for oracle ASM. Activities for database prompt use oracle user, for activities in oracle ASM use grid user

useradd -u 54331 -g oinstall -G dba, asmdba, asmoper, asmadmin, racdba, grid 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/85ccd1ae-4742-4ca1-8fbb-0cb24a447783" />

### 1.6: Change the password of the grid user.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5c55b3f1-7d05-4121-b747-66ba5ceb2cd4" />

### 1.7: Create the directories for the database installation.

For Oracle home database without ASM:

These are the normal things we know. But remember one things, in prganization this location of Oracle Home and Oracle base will be completely different than this, some organization /u01 will be /opt or /u03, check the oratab file to know the Oracle home location, this generic location we use is not default. We can change it according to the requirement. 
<pre>
mkdir -p /u01/app/oracle
mkdir -p /u01/app/oracle/product/19/db
chown -R oracle:oinstall /u01
</pre>

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/47bd192c-0948-4189-88d1-3d27868d44e9" />

***

For ASM: For ASM and grid we also have to make them separate from without ASM
<pre>
mkdir -p /u01/app/grid/product/19/grid
chown -R grid:oinstall /u01/app/grid      //For ASM Binaries make grid user the owner.
chmod -R 755 /u01      //Inside u01 directory whose owner is oracle user, the grid directory inside u01, app , its owner will be grid. 
</pre>

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e9c1ef09-2fc9-4aa4-9cae-02728797177c" />

## Step 2: Configure Oracle ASM. Run: oracleasm configure -i
This configure the Oracle ASM, or set up the Filesystem like mkfs.xfs which configures a Logical Volume to work with XFS Filesystem, this will make the storage 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f047f3e4-fa72-43aa-ad50-3b66b37d69ba" />

***

There will be certain questions here which will detarmine this things: Default user to own the driver interface this means which user will manage the ASM Filesystem. The answer will be grid user. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5408e567-d2b1-453f-8005-db755b77d3bb" />

***

Default group to own the driver interface this means which user group will manage the ASM Filesystem. The answer will be oinstall user group as it makes sense, both oracle user and grid user falls under oinstall user group. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/04d45a56-acef-443e-934d-fda9cdc08956" />

***

Start Oracle ASM library driver on boot (y/n) [n] means

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2445933d-620b-48ec-946a-d786156e8d86" />

## Step 3: Load/ Initiate Oracle ASM. Run:
<pre>
oracleasm init
OR
sync
shutdown -r now
</pre>
This oracleasm init means it will do the changes in the OS Kernel Layer. Then you need to restart the OS like to make some changes reflect in the database we need to restart the database we need to reatart the OS too here, to reflect the changes made on the OS. Either run the 1st command or the bottom 2 commands. The 2nd option will restart the VM entirely and will take a large time. So run oracleasm init, will do this without restarting the entire VM.  

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/50593d9b-bc9e-4c82-b565-173b9fcb7c88" />

***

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

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6647a004-1238-46cd-baf6-c3ba8d12cbb6" />
 
***

See /dev/sdb/ sdb(or storage device b) is our newly added disk. 

## Step 6: Now I want to divide this 20 GB disk into 2 parts of 10 GB each, into sdb1 and sdb2. Use fdisk /dev/sdb

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e8f8a07e-3212-4873-b545-cab5651b91b2" />

***

Now n is for creating new partition so write n.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/33472b86-eaaa-4ad0-a3b6-cc4a3644c17c" />

***

From there do that is everything default.

.......................................................................................................................................................

### Note: Imagine your hard drive (/dev/sdb) as a massive, continuous highway of billions of tiny storage blocks called sectors (each typically 512 bytes), lined up one after another from sector 0 to the end of the disk. 

The Physical Hardware Level (Sector 0)
The very first sector on the hard drive (Sector 0) is called the Master Boot Record (MBR). Buried inside it is a tiny 64-byte table divided into exactly 4 slots. A slot is, like this:

 slot 1 : sector 1 - sector 654, slot 2 : sector 655 - sector 879, slot 3 : sector 890 - sector 1654 , Slot 4 : sector 1655 - sector 2654

Now, sector 0 slots is not modern table what we see on excel or on a relational database, but its not, its actually some kind of physical hardware hardcode, where a piece of silicon, is divided into 4 parts and a very specific maths circuit is drawn on it, this stores the default data that slot 1 room walls will be from here to here etc, this piece of silicon is placed on the hard drive itself on the computer. This is absolute basic thing of a computer and cannot be changed. 

Every OS whether its the hyper efficient and versatile Linux or corporate specific OS like windows, this logic is actually fitted in all their building block itself, that always search for this specific silicon when you start working (this is written on the motherboard that look for this sector 0 when OS start working), this logic is completely if else level where 0 means not work and 1 means work, so if someone tries to change sector 0 then the entire OS will find 0 and not work, as if the building block collapses all of the building will collapse, anyone wants to change this fundamental thing or even create a copy of sector 0 hardware in a machine they literally have to create an OS from scratch to do this.

This the primary partition p, the default option, the other extended option e, is this:

The Extended Partition Workaround (e): If you need 5 or more partitions, you sacrifice one of your 4 slots for an "extended partition." The last slot will be a linked list which will point to the next partition one by one.

.......................................................................................................................................................

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/eba0fb1b-6ade-4863-b5a9-6a8ef54ad76c" />

***

Again give the default 1. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1fb01ee1-2a8a-4048-ac6c-edf055fa2e3e" />

***

Now see, it is saying to give the size of the 1st sector, just enter here and it will take the default value

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e885b3d6-9666-4f9f-bccf-9ad0fd59b41c" />

***

This 2048 is actually a gap between sector 0 and sector 1, this 2048 is exactly 1 MB gap, The "Guard Zone" (Sectors 0 to 2047)
That 2048-sector gap equals exactly 1 megabyte of storage. Modern operating systems and partitioning tools automatically leave this space empty for very important reasons:

Sector 0 is Preserved: Sector 0 sits right at the very beginning, holding the MBR map (Master Boot Record). By starting your partition at 2048, fdisk guarantees you never accidentally overwrite the master map.

Now it says to give the size of the actual first partition:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a90b31f5-d5d9-4e49-b680-733371751c05" />

***

We give it 10 GB, and see the 1st partition is created, see second time its showing partition 2,

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7822ba00-f4cc-4702-a689-0c8683f74e4e" />

***

By pressing enter the rest of the remaining space is taken by the OS to create the 2nd partiton, The press w and enter to save the changes on the disk (from the help m command, w is given to save the changes)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f6e2e44b-ec1a-4972-9c55-4c268396d4b2" />

***

See the sdb got divided into 2 parts sdb1, sdb2.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7c60019d-5d0f-4b5d-9475-12d8ccf5da65" />

## Step 7: Now we have to create disk group. Use the command oracleasm createdisk DATA /dev/sdb1

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/321505ce-873f-4fa5-a163-17582c92ccfa" />

***

DATA will be the name of the disk created on the first partition sdb1, this is the naming convention but we can give other names as per requirement, this will hold the data files, control files, redo log files, etc, that why the name.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/79aa8f2d-7e94-4e00-a3af-d2c5c1c72eb5" />

***

With this command **oracleasm listdisks** will give the currently created disks.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/23daad12-9a73-4dea-9bdd-74b3f894c4d7" />

***

We created a second disk group FRA on the 2nd partition sdb2, by the name we understood that we will keep the backups, archive log files, second control files inside this disk.

We can't create 2 disk group on the same physical partiton, so to create this 2 disk groups, we needed to create 2 partitions. 

Disk group is a logical entity, the phyisical disk /dev/sdb, and its partitions are physical entities where the data will be present. 

## Step 8: Install the ASM or GRID Software. Unzip the grid software inside /u01/app/grid/product/19/grip/

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f2b85e20-751a-4e4f-a407-a920b94d905c" />

***

Now we need to make the owner of this software to grid user from root user. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2c2c9438-c255-4574-b472-f040e6a3f589" />

### Step 9: Now login as grid user and go inside /u01/app/grid/product/19/grip/ and run ./gridSetup.sh

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/79fc325d-5c3c-417c-8316-5cb7f311997c" />

***

A graphical window will appear.

## Step 10: Now follow the steps.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8e59f5d3-3df0-44cf-89ca-34bb5fbcebf3" />

***

The first option is for setting up Oracle Real Application Cluster(RAC, the one with multiple instances for a single database), 3rd option is for upgaradation like from 12c to 19c, last option is only for setting up the software only. We will choose the second option, this will configure oracle grid infrastructure for a standalone server:

The core difference between these two options comes down to decoupling installation from configuration: "Software Only" just drops the application files onto the disk, while "Oracle Restart" drops the files and immediately builds the active background management engine for a standalone server.

### 10.1: If the disk group name, different from what you have given change it,

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c8f3167c-cfa9-4793-b7ae-294b781bf63f" />

***

Now the second option, types of reducdancy, select extrnal. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/96ede228-eb47-4310-b1b4-3a12e7fdc854" />

***

Now see we can't see the physical disk /dev/sdb1 which we uses to create the disk group DATA is not showing anywhere. Because the location has been different. Click on change discovery path.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3cb667bf-06e5-4a31-a44d-74083f4cc971" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8fb7d6ba-e3e7-4a9e-a35a-c710f1553b69" />

***

Change it to this path: /dev/oracleasm/disks/

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e0c77f37-7418-42e4-b16f-359d647a4844" />

***

Click on ok, see the disks are showing up now:

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bff90c73-3590-4fe6-ae32-57673d3d05cf" />

***

Now select on DATA disk. Click on Next.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2602943d-321f-4bc5-8ce9-50d1da56dc02" />

### 10.3: Now as before give the passwords for sys. Then click on next.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4373d86e-b4a2-4bdd-8ac1-053aab4f15ff" />

### 10.4: Now again skip the option like we used to do before for oracle enterprise manager and dont select this and click on next.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5871ff39-b06a-476e-bced-0b4e37390ff5" />

### 10.5: See this were the user groups were created during pre-requisite package download. Click on next.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/14196231-59ce-4a90-af19-653dcc953317" />

### 10.6: This is the grid base location just like Oracle Base. Click on next.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e2f70545-fb0d-4e0b-86ed-318142b5f5fc" />

### 10.7: Skip this step or if you want you can select it, click on next.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3ca9d385-25b6-45b9-a1df-043a95f2adb7" />

### 10.8: Then a pre-requisite check is done. This warning is come, one is about physical memory and is showing not fixable, the another is about a package and it is flixable, as it is written under the fixable. Click on the fixable second option and click on fix and check again. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e4bc8d6e-82e3-4c7a-9322-52915776220a" />

***

It is saying to run this script as a privileged user or root user on another terminal. Do it and click on ok. Click on ok. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/23754798-ac2e-4ff6-b576-84450620005e" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bf1e41d9-31a1-4c94-9c0d-314171ec178a" />

***

See now that warning is gone. Now for the unfixable one, click on ignore all. And click on next. Again click on ok for the new window. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/aed0164a-7444-4d0c-ab65-a130d587ba7a" />

***

Click on Install. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ec6a550a-6553-4b26-8545-9ea927bf5668" />

### 10.9: Now that this error come.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/92645088-ae63-4e07-a986-c2196d1994b7" />

***

It says no such file or directory, this means this directory is not there. So just create the directory.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ac8ecd8e-fa4c-4de2-814f-17af5c0b5a7a" />

***

Here we tried to create the oraInventory directory under /u01/app, it showed permission denied for grid user, so we login to oracle user create the directory and give all users of oinstall group (grid user also belongs to oinstall group) the permission set of read, write and execute so that grid user can access this one for installation.

As the error comes the GUI will exist itself. Again follow the earlier steps and it will be successful. See the installation is in progress. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3d76da33-dbb8-4a26-80a7-3b5682b8e4ef" />

***

They said to run this script as root user, so do this.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/67365ac3-af2e-4eb2-9189-e33b3dc9f9c4" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3935a3d3-c8c0-47aa-9765-eb08a6b3689b" />

***

And click on Ok.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9536412c-f40c-47d4-915b-36e8aff1dd59" />
