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

<img width="558" height="112" alt="image" src="https://github.com/user-attachments/assets/30453773-0748-47e3-a75b-d6d61be8e8e7" />

Now lets delete the table. 

<img width="470" height="195" alt="image" src="https://github.com/user-attachments/assets/1550a755-071c-43b0-92aa-bc42c5987751" />

Now we have to take the database to mount state and go to the rman tool. 

<img width="726" height="457" alt="image" src="https://github.com/user-attachments/assets/da3088bd-e4f5-4fff-ac79-cec6f608047e" />

***

<img width="672" height="131" alt="image" src="https://github.com/user-attachments/assets/3a2c8186-1f8f-43bb-bdab-0c08457d4e79" />

***

<img width="1460" height="613" alt="image" src="https://github.com/user-attachments/assets/82604737-5a6e-4fe9-819b-4dd2236add19" />


Also we need to reset the logs after recovery. This reset logs is also required after incomplete recovery just like after recovering comtrol file. 

<img width="436" height="378" alt="image" src="https://github.com/user-attachments/assets/cdc6b1e7-9b49-43f5-b54d-21efb63cfa1d" />

See the table is back again.


## 2nd Way: By using SCN number

2nd is by using the SCN number of the last commit before the deletion of the deletion of the table. 

<img width="393" height="153" alt="image" src="https://github.com/user-attachments/assets/ad7c87ce-a150-4569-852e-fa1bcaaa5b73" />

We will use this to recover. This time lets delete the whole user itself. 

<img width="677" height="298" alt="image" src="https://github.com/user-attachments/assets/123761eb-1f70-4c73-a2e6-40e807e0b7e3" />

***

<img width="437" height="150" alt="image" src="https://github.com/user-attachments/assets/72d46b5a-28cd-4018-ad4f-f0373c70dfe8" />

***

<img width="1461" height="747" alt="image" src="https://github.com/user-attachments/assets/5c1d34ba-2a23-4175-9890-3dc5f7368570" />

***

<img width="328" height="336" alt="image" src="https://github.com/user-attachments/assets/8971ed4e-b4c3-476c-982d-ffe9491e0457" />

See the user and its tables are back. 


# Backup script:

