# Incomplete Recovery:

Like for example we have created a table some hours back and it got deleted by mistake. We can then restore that by recovering our database as it was before the time of deletion. We need to know when the table got deleted and we can use that time to restore our database as it was 1 second before. 

When we commit the background process CKPT takes the SCN number of the time of commit and put it in the header of datafile. We can use that for the recovery. 

For this recovery to work there needs to be an active backup of the database. The restoration will use the archive logs to do the recovery. 


As for why this is called incomplete restoration. In case of complete restoration or recovery we recover the whole thing, the things happened between the creation of the database uoto current time everything is recovered. But this will complete our objective of recovering an important table if its deleted by mistakenly. This is possible with the incomplete recovery which recovers the database to the state it was before the table got deleted. So this is called incomplete recovery as the whole thing (the deletion of the table) doesn't get recovered. 


## 1st Way: By using timestamp:


We cab do this incomplete recovery by 2 ways. First is by using the timestamp before deletion. 




Also we need to reset the logs after recovery. This reset logs is also required after incomplete recovery just like after recovering comtrol file. 


## 2nd Way: By using SCN number

2nd is by using the SCN number of the last commit before the deletion of the deletion of the table. 




