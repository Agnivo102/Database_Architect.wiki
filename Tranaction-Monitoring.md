Vi:

shift + gg : Go to the top of the file

shift + g : Go to the top of the file

/word: Will search in the vi editor.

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
