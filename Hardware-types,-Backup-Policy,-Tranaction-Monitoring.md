# Hardware where data is stored in indystry:

Disk and Tape

Disk is where the datafiles, control, files, redo logs files, archive log files, backup are stored. Disk is extremely expensive as its Input and Output is faster (Disk is like SSD). Transactional data is stored in disk.

In tape the historical data like the transaction 2 years ago is stored in there. Tape is much cheeper. 

There is a dedicated team in the industry for this. 

# Backup Strategy in the Organization:

It refers to the strategy an organization has for keeping their backup. One thing:

If Database size < 1 TB
Every Sunday they will trigger a full backup, 

If Database size > 1 TB
Every Sunday they will trigger a level 0 backup, 

Incremental Level 0 backups will always look for the last level 0 backup taken, if it founds that backup in ok condition it will take the backup of the changes that happen after that last level 0 backup. If it doesnt found a previous level 0 backup it will take a full backup. Level 0 backup is a type of full backup. 

So in sunday they will take a level 0 backup.

In the week they will they will take 

Mon/Tue/Wed/Thu/Fri/Sat -> Level 1 Differetial or Cumuative Backup. 

Remember the cycle which we learnt a way back:

<img width="828" height="552" alt="image" src="https://github.com/user-attachments/assets/9f32d8a3-bb8f-4005-be8a-4b1ff8f96e22" />

There will be a missing chain incmplete in the chain. Remeber the strategy.
<pre>
Sunday -> Level 0
Monday -> Level 1 Differetial
Tesuday -> Level 1 Differetial
Wednesday -> Level 1 Cumulative
Thursday -> Level 1 Differetial
Friday -> Level 1 Differetial
Saturday -> Level 1 Cumulative
</pre>
Then again the cycle repeats. This is also a backup strategy. 

Then archive log is also exteremly important. We learnt that we have to delete the archive log to manage FRA space. So we have to take the backup for archive logs.

Every day every: 4 hours, 6 hours, 8 hours, 12 hours

Archive log backup happens. If the client is very critical and they have the consant need for more space of disks, every 4 hours trigger a archive log backup. If the client is not that critical every 6 hours trigger a archive log backup, If the client very less critical and they have the sufficient amount storage, we can keep archives 12 hours as a retention, every 12 hours trigger a archive log backup. 

Every day every: 4 hours(6 time in a day), 6 hours(4 time in a day), 8 hours(3 time in a day), 12 hours(2 time in a day)

Archive log bckup gets us more space as the backup size is less than the original files as it is compressed, and we can delete the archive logs itself, we will get more space. 

### Why logical backup only will not be a part of backup's policy:

Logical backup will not be an organizations backup policy. Because logical backup takes the backup of the database in sql format in binary dum file. it doesn't have the ability to do take archive log backup. Archive logs are extreemly important (as imagine at 3 am we took the last backup, the database crashes at 10 am, we have the backup present of the data upto 3 am we can recover from that. But what about the data from 3 am to 10 am. That we get from archve log and archive log backup. So archive log backup is exteremely important). So any organization's backup strategy will always include physical backup. 

Logical backup will be needed in migration activity.  

# Vi editor options:

shift + gg : Go to the top of the file

shift + g : Go to the top of the file

/word: Will search in the vi editor.

# Transaction Monotoring:

SID, Serial# Id sql id:

When an user fires a sql statement in the database, sql id, serial id, serial# is generated , its just a random number.

An user User1 has logged in once and did these 3 transactions.

<pre>
User1 -> Executes SQL -> INSERT(Statement) -> Genarates session id(2345) -> Generate serial# id -> (36353) -> Generates sql_id(124hnkf1)
User1 -> Executes SQL -> UPDATE(Statement) -> Genarates session id(2345) -> Generate serial# id -> (13213) -> Generates sql_id(dflj5635)
User1 -> Executes SQL -> SELECT(Statement) -> Genarates session id(2345) -> Generate serial# id -> (44532) -> Generates sql_id(hew3245g)
</pre>

Session id can be same if the same session id(a random number) remains but it can also be different, (that is an oracle internal thing), the serial# id (a random number) will always be different and sql id (a random alphanumeric number)  always be different for different sql statements. 

<pre>
User1 -> Executes SQL -> INSERT(Statement) -> Genarates session id(2345) -> Generate serial# id -> (36353) -> Generates sql_id(124hnkf1)
User1 -> Executes SQL -> UPDATE(Statement) -> Genarates session id(2315) -> Generate serial# id -> (13213) -> Generates sql_id(dflj5635)
User1 -> Executes SQL -> SELECT(Statement) -> Genarates session id(1345) -> Generate serial# id -> (44532) -> Generates sql_id(hew3245g)
</pre>

This can also happen. 

Now there is an option

parallel in sql itself

INSERT /*+ PARALLEL(3) */ INTO table (id) VALUES (10);

This is just ececuting a single statement through parallel processing so that the statement runs fast.

<img width="1111" height="97" alt="image" src="https://github.com/user-attachments/assets/ce6e4a1f-859e-45de-9f25-4eb9abd0eaa2" />

<pre>
User1 -> Executes SQL -> INSERT(Statement) -> Genarates session id(2345) -> Generate serial# id -> (36353) -> Generates sql_id(124hnkf1)
User1 -> Executes SQL -> INSERT(Statement) -> Genarates session id(2345) -> Generate serial# id -> (13213) -> Generates sql_id(124hnkf1)
User1 -> Executes SQL -> INSERT(Statement) -> Genarates session id(2345) -> Generate serial# id -> (44532) -> Generates sql_id(hew3245g)
</pre>

See the sql id is same as the sql statement is the same just executed parallerly in 3 parts, but the serial# id will always be different for every execution even if the sql statement is the same. Remember if we have to kill a transction we need to do

Alter system kill session 'sid,serial_id' immediate;

Serial id it the primary key we need to point to a spacific execution. 

Now sometimes a transction may take too long to execute like 1 hour, it can happed for many reason like it cannot complete the trasaction for some reasons like maybe row locking or something else. This transactions are called Long Running Tranaction or LRT. This can slow down the database down for obvious reasons, as it keeps the resources like CPU, RAM, Disk (SSD, Secondary Memory) to itself which slows the database down or not let to do nay transaction. 

Now if that happenes we need to kill the transaction. We can get the transaction details;

select s.SID, s.SERIAL#, s.USERNAME, s.MACHINE, s.PROGRAM, s.EVENT, s.SQL_ID, s1.SQL_TEXT from v$session s inner join v$sql s1 on s.SQL_ID = s1.SQL_ID;

<img width="1906" height="328" alt="image" src="https://github.com/user-attachments/assets/733a376b-881d-4ce0-8984-c98ea243b5f2" />

Now we have to write many sqls for this things. Oracle has given a utlity tool for this called oratop. This the location of the oratop executable file. We need to execute the file. 

<img width="751" height="163" alt="image" src="https://github.com/user-attachments/assets/84c2cca2-568b-4162-92f5-7d8d89febfe2" />

This tool lets us see the cauurently active transaction details. These are the options which is given as options to include with oratop.

<img width="1085" height="298" alt="image" src="https://github.com/user-attachments/assets/ec234807-3d8c-4183-b8ed-9c45060b44e9" />


<img width="802" height="45" alt="image" src="https://github.com/user-attachments/assets/e2fddac8-7f40-43d0-94c4-60fff7af92e9" />

./oratop -f -r -m 5 / as sysdba


-f denotes full screen. 

<img width="1716" height="637" alt="image" src="https://github.com/user-attachments/assets/26679588-c656-4037-a555-1f6b48a49d4f" />
