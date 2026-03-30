# Install Oracle database without using dbca:

### Step 1: Login as root user and install these pre-requisites by typing these commands in terminal.

yum install -y \
binutils \
gcc \
gcc-c++ \
glibc \
glibc-devel \
ksh \
libaio \
libaio-devel \
libgcc \
libstdc++ \
libstdc++-devel \
make \
sysstat \
unixODBC \
unixODBC-devel \
compat-libcap1 \
compat-libstdc++-33

<img width="1879" height="917" alt="image" src="https://github.com/user-attachments/assets/a31b65a8-120e-400a-8ff5-b8c57f75a506" />

***

<img width="1912" height="812" alt="image" src="https://github.com/user-attachments/assets/4f510a9c-8b16-41ce-b3d3-ab160ee84fb5" />

***

<img width="1908" height="836" alt="image" src="https://github.com/user-attachments/assets/4a9ce489-5065-4337-b1fa-267bd8045e81" />


Now the pre-requisites are files that the application needs to run. Every application needs permission and assistance from OS to run. So it would need a way to communicate with the OS. That job is done by kernel which is the interface between the application and OS. Now to make sure the application run properly the kernel needs some files which would attune it with the application. That is this pre-requisite files. Previously we downloaded them in a single package (yum list oracle* -> yum install oracle-database-preinstall-19c.x86_64), this time we downloaded them separately by this command. 



### Step 2: Now we will create the oracle user in the user group oinstall. Previously the Database configuration Assistant did that for us but this time we will do that by ourselves.

<img width="466" height="86" alt="image" src="https://github.com/user-attachments/assets/f807ac02-839e-4f69-976a-880b943e4305" />

Now these (groupadd oinstall) are the just the standard linux command for creating an user group. As for dba and open, an user can be in multiple groups. SO Oracle user belongs to multiple user group. 

<img width="635" height="52" alt="image" src="https://github.com/user-attachments/assets/451cc2bb-0bec-417a-be89-b9255ae7a734" />

Now these is the standard command for creating an user in linux. Line option g is for denoting the primary user group and line option G is for denoting secondary user group or groups.

<img width="628" height="145" alt="image" src="https://github.com/user-attachments/assets/44b822e1-a9da-46cb-810a-5fe6a340814a" />

We set the password for the user oracle. We can also change of any user with this command. Only root user can change password. 

### Step 3: Now edit a file sysctl.conf inside etc directory. 

Add these lines in the last lines. 

oracle soft nofile 1024
oracle hard nofile 65536
oracle soft nproc 2047
oracle hard nproc 16384

applmgr soft nofile 1024
applmgr hard nofile 65536

<img width="781" height="461" alt="image" src="https://github.com/user-attachments/assets/46e6c4b4-d60b-4f00-bdd5-43cbc1d7b941" />

***

<img width="572" height="347" alt="image" src="https://github.com/user-attachments/assets/8dde1a4b-38d6-4fb4-b43f-dc9b73c7c99e" />


### Step 4: Now edit the /etc/selinux/config file.

 
<img width="815" height="443" alt="image" src="https://github.com/user-attachments/assets/fc615334-4080-49b1-831a-7ff3ccbe703c" />

Now as before change this to 'permissive'.

<img width="823" height="444" alt="image" src="https://github.com/user-attachments/assets/4606b835-4bb1-4c04-a034-25a9698664a7" />

### Step 5: Now lets create the directory structure for u01 as before (/u01/app/oracle/product/19.0.0/dbhome_1).

<img width="730" height="477" alt="image" src="https://github.com/user-attachments/assets/a4f9a522-b8a3-41cf-8098-b17d9da1d91d" />

### Step 6: Now unzip the oracle database application file in the dbhome_1 sub directory from the shared folder.

<img width="775" height="52" alt="image" src="https://github.com/user-attachments/assets/4474c996-4e6a-4bb1-a728-1f4f3449aae4" />

### Step 7: Now change the owner of u01 directory and sub directories inside it to the oracle user.




