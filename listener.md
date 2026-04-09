# Listener:

Listener is the link between an user and instance of the database. Like in an office one can only enter through th4 gate after the gatekeeper or security gaurds opens the gate for the visitor. In the same way an user can only connect with the instance of the database when the listener allows the user to connect. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/acad10be-f2cd-471d-9664-840dc4caec79" />

This is where the listener should be in the Oracle Database Architecture Diagram. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/41435e0d-9743-4df3-bf19-c61caf464a31" />

Now a listener is there in our  by default. We can see it by using this command in terminal in linux not inside dollar prompt of the database. 

netmgr

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2b6fed20-9cf4-435f-a18f-c2d5a20f877a" />

Now we will not use the default created one. We will delete this and create our own.

## Create a Listener:

### Step 1: Do the network setting in the Linux virtual machine with the Ip address you are using.

### Step 2: Go to netmgr and click on the listener option and click on the + sign.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2d7698b9-39e6-4ece-84ff-0319f3af2641" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e0ce7be9-e953-4b53-9c96-204b7a4d04eb" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0364363b-8e21-4097-b85a-41fcf9466f94" />

### Step 3: Give the Listener name, Ip address and the database it will serve.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/37667819-8f6f-45b5-b89f-3f439953b09a" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4a6662c8-d379-465a-a459-960abf123e5c" />

**Give the Ip address of the bringed adapter here.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/fbee5960-24ee-477b-9e19-aedf707f738c" />


Now in the port number it is given 1521. This port number is basically like a gateway for data packets. Like in a bank there are separate entrance for emplpyees, customers, vendors etc for security and other reasons. There are different port numbers in networking. 1521 is the port number for oracle data packets. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/758d2e92-ce96-4723-8e06-c101b06efe05" />

**Now give the database name which it would serve.**


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0b48b3eb-fb68-4995-b938-160b27321c62" />


### Step 4: Check this location.

ORACLE_HOME is a Linux variable and by $ORACLE_HOME we are going into the location by shortcut.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e9179623-c83c-4a93-99e6-bc74cbe18d33" />

This listener.ora file got created when we created the listener.

### Step 4: Start the listener. 

lsnrctl start listener_name

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1e8678eb-d575-4367-b844-fcf064aa1b17" />

With the help of listener other user can login to the database. See with listener we can login as root user but when we stop 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ba525904-9f58-4e19-b622-acf838a5787d" />

### Note: Another way to start the listener using another prompt (lsnrctl):

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/31ba7a1f-51c7-4e60-b79d-79e2cbdd9657" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/be9f5e57-024a-41e8-bcd0-0cb6c5b43522" />



# TNSName:

To understand TNSNames lets understand this scenario. To enter an office someone needs to show an Id card to the security gaurd to verify their indentity. TNSNames is this Id card which an user needs to show to the security gaurd (Listener) of the database to login to the database. 


# Delete a Database:

### Step 1: Open the dbca.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/00f78c4c-842c-490c-a247-d13c6f2f8940" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/de0db9c7-aac0-496f-8718-85d6df14b907" />

### Step 2: Select the database you want to delete.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b22cfb7e-3ae5-4d11-b8f1-950c9c4589d2" />

### Step 3: Give the password of the sys user.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3a9c4121-d4e3-40f3-a1b7-627e79b3fedc" />

### Step 4: Follow the steps.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9fd73334-4e0d-499e-9b16-24c5b0beec3e" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/12d54002-ec1f-469e-8d7d-47eaebc7bdb7" />

### Step 5: This following physical files will be deleted with the database deletion. Click on finish.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/284cb7b1-0ece-432d-9c00-3ddb975e4620" />

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5a334053-a148-4783-b009-de4af8f56568" />

**There its completed. The database has been deleted.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3af07876-2ff1-4797-8205-87b05bf6b282" />

