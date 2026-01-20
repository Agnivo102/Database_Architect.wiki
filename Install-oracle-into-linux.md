# Install oracle in Linux Virtual Machinw

**Before installing a 3rd party software its to set up some pre requisites like set up some kernel parameters like in windows we have to download some dll files. In linux we also have to do that. Those pre-requisites are called rpm files in Linux.**

## Lets set up the pre-requisites:

### Step 1: Enter into the system as root.

### Step 2: Go to the upper right corner of the screen and click on according to the images ( wired, connect)

<img width="1920" height="971" alt="image" src="https://github.com/user-attachments/assets/dc1fdeea-e6fb-4298-800c-c6b5abc80d41" />

<img width="1920" height="967" alt="image" src="https://github.com/user-attachments/assets/74ce4413-27d4-4570-aaba-6aa20f8d5279" />

<img width="1916" height="1022" alt="image" src="https://github.com/user-attachments/assets/fcd07729-ecd7-4509-b4ba-eeda0a60cd7f" />


### Step 2: To test whether the network working or not got to terminal and type ping www.google.com. If you get a output then the network is working. Then type Ctrl + z to stop it.

<img width="1106" height="608" alt="image" src="https://github.com/user-attachments/assets/7599e05c-9ea0-4d56-bbd1-9621fbddb75b" />


### Step 3: Now type yum list oracle*. Thsi will display the pre-requisites required to install oracle into your system.

<img width="1920" height="963" alt="image" src="https://github.com/user-attachments/assets/4376ec03-9311-47cb-a629-2028cd414dc0" />

### Step 4: Now we will use oracle version 19c. So install the prerequisites for that version.

<img width="1920" height="964" alt="image" src="https://github.com/user-attachments/assets/184348dd-8b6b-4ae8-940f-2d6ac04ca989" />

<img width="1909" height="736" alt="image" src="https://github.com/user-attachments/assets/1664b4bf-00bf-41fb-a74e-1cec4c099981" />

<img width="1904" height="501" alt="image" src="https://github.com/user-attachments/assets/9be205e5-d576-41cc-9807-8a9a348a1205" />

### Step 5: Now this installing pre-requisites has automatically created an user oracle into the linux system with the user group oinstall. We need to change the pssword for that user. For that type passwd oracle.

<img width="566" height="183" alt="image" src="https://github.com/user-attachments/assets/d2b92bca-22bf-4343-b5b9-1c6b8b0d47f9" />

### All the pre-requisites are done setting up. Now lets install oracle inside the system.

### Step 1: Create the folder path where the software will be installed. This is the folder structure used as a standard with oracle.

<img width="899" height="157" alt="image" src="https://github.com/user-attachments/assets/a27e3b61-a0b9-4c10-9461-7d53b30fe655" />

### Step 2: Download the oracle dbms software from here https://drive.google.com/file/d/1FochsJ7O82yRyDuE1sAz043ostSbkCqy/view. Then put the file in the shared folder.

### Step 3: Go into the location and unzip the file. Type unzip filepath to unzip it.

<img width="818" height="36" alt="image" src="https://github.com/user-attachments/assets/e1909a68-7c2b-4c5c-8eb8-de6e0d784408" />

<img width="851" height="613" alt="image" src="https://github.com/user-attachments/assets/802fc783-62d8-4b5b-995d-5dfa36eb333d" />

### Step 4: No change the permission for every sub directories under u01 to give everyone at least read and execute permission. Also change their owner to oracle from root.

<img width="842" height="870" alt="image" src="https://github.com/user-attachments/assets/0dcf792b-4a27-4bbb-a1b9-6d32c5d42494" />

### Step 5: Now edit a file. vi /etc/selinux/config. Change the enforcing to permisive.

<img width="938" height="618" alt="image" src="https://github.com/user-attachments/assets/22601e5f-e973-4526-889a-875e30c96cf2" />

<img width="955" height="502" alt="image" src="https://github.com/user-attachments/assets/10662617-34aa-4c64-9aa1-ef10cb9b6822" />

**This change that so that other user can connect to the database. with enforcing others user cannot connect to the database. with permissive they can**

### Step 5: Now logout as root and login as oracle user. Go to the location where the file is unziped.

### Step 6: Run the command ./runInstaller

<img width="728" height="409" alt="image" src="https://github.com/user-attachments/assets/9c5063fb-84b4-4598-b5d4-f37f01016d9d" />

### Step 7: Follow the process in the wizard according to the images. Click on next.

<img width="812" height="625" alt="image" src="https://github.com/user-attachments/assets/b8e2b893-f944-40cb-863a-c452bdd4edbc" />

<img width="814" height="626" alt="image" src="https://github.com/user-attachments/assets/dcc469a1-b81f-41c1-b4fe-db858ec9e886" />

<img width="818" height="624" alt="image" src="https://github.com/user-attachments/assets/3be02d15-dcd8-4655-8e28-ebb2cf508063" />

<img width="812" height="619" alt="image" src="https://github.com/user-attachments/assets/88b67c9f-d1ba-414b-a43a-a7b8559e0e26" />

<img width="814" height="624" alt="image" src="https://github.com/user-attachments/assets/c0024c82-b192-41ec-80b1-ae7c7540d583" />

**Also this is the path where the logs will be stored.**

<img width="811" height="621" alt="image" src="https://github.com/user-attachments/assets/c4319ea7-5567-4560-b10d-84cfe571787a" />

<img width="813" height="619" alt="image" src="https://github.com/user-attachments/assets/0d37c28d-3618-4ed3-b9ee-29a0cf8b4e53" />

<img width="816" height="619" alt="image" src="https://github.com/user-attachments/assets/27f282ef-833a-4a6a-8539-ad7ca26abaa9" />

**Here a pre-requisite check will be done. If the pre-requisites are not set then cannot proceed.**

<img width="809" height="619" alt="image" src="https://github.com/user-attachments/assets/2a702e70-b325-4c67-81de-035f62883384" />

**Click on install.**

<img width="819" height="622" alt="image" src="https://github.com/user-attachments/assets/f7ee1b37-2494-4a8d-bbb4-958a339556c6" />

**The installation has started. It will take some time.**

### Step 8: Login as root in another terminal.

<img width="413" height="245" alt="image" src="https://github.com/user-attachments/assets/4400223e-430d-40e2-88de-0b2a99884d90" />

### Step 9: Run the scripts shown in the wizard.

<img width="1375" height="801" alt="image" src="https://github.com/user-attachments/assets/0c2f14dc-1f43-432e-b49c-65f3ad066eb0" />



