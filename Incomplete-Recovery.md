# Incomplete Recovery:

Like for example we have created a table some hours back and it got deleted by mistake. We can then restore that by recovering our database as it was before the time of deletion. We need to know when the table got deleted and we can use that time to restore our database as it was 1 second before. 

When we commit the background process CKPT takes the SCN number of the time of commit and put it in the header of datafile. We can use that for the recovery. 

For this recovery to work there needs to be an active backup of the database. The restoration will use the archive logs to do the recovery. 


As for why this is called incomplete restoration. In case of complete restoration or recovery we recover the whole thing, the things happened between the creation of the database uoto current time everything is recovered. But this will complete our objective of recovering an important table if its deleted by mistakenly. This is possible with the incomplete recovery which recovers the database to the state it was before the table got deleted. So this is called incomplete recovery as the whole thing (the deletion of the table) doesn't get recovered. 


## 1st Way: By using timestamp:


We can do this incomplete recovery by 2 ways. First is by using the timestamp before deletion. 

<img width="677" height="844" alt="image" src="https://github.com/user-attachments/assets/3fcd7d87-01de-4b76-873c-a06672222730" />

Now don't forget to commit the table.

<img width="358" height="252" alt="image" src="https://github.com/user-attachments/assets/6e6ef2b1-e61c-409e-9169-00c328f867c9" />

We have created an user and a table with it. Now lets see what is the current timestamp so that we can use it for our incomplete recovery. 

<img width="394" height="115" alt="image" src="https://github.com/user-attachments/assets/accd5340-30ce-47fd-88c1-b6490a756f77" />


Now lets delete the table. 

<img width="470" height="195" alt="image" src="https://github.com/user-attachments/assets/1550a755-071c-43b0-92aa-bc42c5987751" />

Now we have to take the database to mount state and go to the rman tool. 

<img width="726" height="457" alt="image" src="https://github.com/user-attachments/assets/da3088bd-e4f5-4fff-ac79-cec6f608047e" />


<img width="748" height="281" alt="image" src="https://github.com/user-attachments/assets/3a322048-92de-491d-b881-a9c54d7454f5" />


Also we need to reset the logs after recovery. This reset logs is also required after incomplete recovery just like after recovering comtrol file. 


## 2nd Way: By using SCN number

2nd is by using the SCN number of the last commit before the deletion of the deletion of the table. 




