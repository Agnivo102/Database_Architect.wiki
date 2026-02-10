# Contents of the oratab file under etc directory under /. 

**It will show the number of database currently in the system.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ae98e44b-ab3d-4fa8-af70-43e0794fbcf3" />


***

# Control file:-

**The heart of the database. It holds the metadata of all the objects and data files.**

**When creating a database it by default has 2 data files. But we still copy it and keep it somewhere else. Because if the server or hard disk crashes then by that we can get back the control file and with control file and spfile we can create the database again.**

## Show the amount of control file we have in our database:

**Show parameter control file;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a1e364e2-ceb6-46e7-8025-2a1e28e54253" />

**One is in oradata - control01.ctl**<br>
**Another is in fast recovery area - control02.ctl**

### Let's create another control file:

**First we have to see by which parameter file the database has started pfile or splife as they have different processes.**

**Show parameter spfile;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7827a957-dcd3-4185-91c2-d01c22e517b2" />

**Lets create the location for control file:**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8bbc4a78-6916-437d-890e-e79c1046cef2" />


### Control file is also a parameter file. 

**Now how can we know if we made change here will the affect will be immediately or needs a restart.**

**Select name, value, issys_modifiable from v$parameter where lower(name) like 'control_files';**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b0d2df2a-26dc-40f6-8b9d-00c39623f5da" />

**This is showing false. Means it needs a database restrart to get the change in affect.**

**Alter system set control_files ='give the firstvalue of the control file', 'second value', 'now the new one the location and file name' scope = spfile;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a8e99e4f-3331-40fd-b6c8-eeca9c107b9c" />


**Now shutdown the database and copy any one of the present control file into that location. Give the same name you have given.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e2dd48c7-53bf-4118-9604-81d4f8af4cf9" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e9eeac87-22fa-497b-a544-b132040d998e" />

**Now start the database and you will see the effect.**

### The database has stopped at nomount state as there is a version mismatch between the 3 comtrol files. The new one we still haven't added any content to it. Thats the reason for it. If this situation arrises just copy the control file with the higher version to the control file of the lower verion.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7334e2a4-02e6-4766-b071-e930c3e922c2" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/90684e1a-0275-428a-bd37-7db11710aa69" />

<img width="367" height="188" alt="image" src="https://github.com/user-attachments/assets/12d78dad-dc39-40b7-9c9d-0d7fd0f6435e" />

<img width="773" height="189" alt="image" src="https://github.com/user-attachments/assets/00b59ca0-ddf5-45fd-bfac-e470d13bbda5" />


### Whole Process for spfile:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/232ea5db-1f43-42be-96ce-8da5f38f9ad2" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/919652a7-bac2-42a1-b83f-c0b28ea7a8cc" />

**Now from next time onwards if the 3 control file is not found then the database will not start. Because the location of all the control files are already set in spfile.**

**Now create the pfile again as the spfile has updated. We have to make the both file same.**

**Create pfile from spfile;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7b20b385-e98f-4c64-b22b-75a6c9b773db" />


**Now stutdown the database and start it with pfile.**

**Now to start the database which starts with spfile by default (only start with pfile if the spfile is not found) we need to write like this.**

**Startup pfile='pfile location';**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6491d803-d15c-4b1e-b4b9-ff16e357b89c" />

Now in pfile we can't directly add a new control file in pfile using alter system. In case of pfile we have to directly add it manually.

Go to the location of pfile. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bfe1f101-be95-4439-8e12-e7890b666a62" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2d05a8fa-8bde-4f16-be39-7a906910d451" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/70311249-dc38-4692-84bd-44d486c5b648" />

**Save the change**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2ce3d563-b73c-494f-8cdc-c06d00025721" />
 
**Next copy the file manually.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/afd03ed4-6784-4e83-9635-cac11531a28c" />

**See the new control file got added.**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5b6002ae-d0b1-4bc5-adf8-c58e83c7373e" />

Now the change is done in pfile. So if we restart the database by only startup command it will 