We know that ASM is a clusterware resources, it means there are multiple background process running to initiate the ASM and multiple databases can use a single ASM Instance and Disk Group. To check the services of all the configuration that has happened till date. Use this command:

crsctl stat res -t OR crsctl status resource -t

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8aae8938-9dfb-4c8a-867e-e25d2ffac03c" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/53770d99-dd02-45bc-b8a8-fd191b638c3d" />

***

Now the first one has the local resources and the second one is the cluster resources. 

Local resources has information related to many things. First and Second one is our Disk groups we have, the status is online it means it is mounted (we can see this disk group details from asmcmd). The second one is Listener and it is also shown online, The third one is the ASM Instance.

Inside cluster resources the last one is my database, my server currently has only one database, so one is showing, if multiple Database were configured over ASM, we could have seen all from here, The status of the DB is showing online that means it is running, the name of the server host1, state is open and it is also showing the home location. We can see all this information from this single command, by the way this is only available for ASM and databases configiured over ASM. 

Now to stop a database configured on top of ASM to shutdown never use shutdown or any of its options. Use the command: 

srvctl config database (//We can see the currently present databases in current server)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/569a85e4-8201-438b-8464-82043bc281bf" />

***

srvctl config database -d prod (//We can see the details of the database name we give)

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5731e1de-d419-4c95-a082-9c762fb8c26e" />

***

See all this details about prod database like its home location, instance name, parameters, location of spfile, role of the databases, disk groups it is taking. 

srvctl stop database -d prod

For some reason the prod database showed this error. 

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bba6cf41-7b36-48bd-aec1-5d90b669d728" />

***

Lets try it with this database.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/12e55da0-0a59-4495-b7e4-69a4d5f35cee" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/410b52f9-41e4-4e1e-b5ae-bdb148e5d212" />


Imagine somewhat made a mistake and forget to add + sign before the disk group name, this is a human error and this can happen. This would let to a data file being created inside the OS Filesystem, and this can drain the space needs for the OS to run. So if that happens we need to move this data file as it is as there can be important data inside, to the ASM Disk. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/80956edf-767e-4656-a9db-53902a47db06" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/88967dce-4a46-48c8-8166-3a9483945c06" />



