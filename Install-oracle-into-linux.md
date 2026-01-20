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

### Step 2: Download the oracle dbms software from here

### Step 3: Go into the location and unzip the file. Type unzip filepath to unzip it.



vi /etc/selinux/config
