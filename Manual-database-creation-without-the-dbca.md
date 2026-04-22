# Database Creation Manually: 

### Step 1: Add the global database name and home location in /etc/oratab file manually.

<img width="731" height="550" alt="image" src="https://github.com/user-attachments/assets/2ff5fcfa-6ad2-4ed2-b905-bdfa14d352d2" />

### step 2: Set the environment . oraenv. After adding the database name and home location in oratab file it is possible to create the oracle environment with the new databse.

<img width="555" height="265" alt="image" src="https://github.com/user-attachments/assets/1b11dad7-ee58-42ec-92cc-088fab5cb63a" />


### Step 3: Now you have to create the pfile in the location $ORACLE_HOME/dbs.

<img width="606" height="360" alt="image" src="https://github.com/user-attachments/assets/44d16051-9797-4b8f-b237-4b06e92807bf" />


### Step 4: For that go in the location and copy an already existing pfile into another one changing the name according to the correct naming convention.

<img width="571" height="85" alt="image" src="https://github.com/user-attachments/assets/9de4921e-7e7a-41b8-b40c-b03069e1817c" />

### Step 5: The go into the pfile and do some editing in it. 

i. Change the name of the database from the previous database to the new database using vi editor option of %s find and replace

<img width="970" height="819" alt="image" src="https://github.com/user-attachments/assets/79479b1a-d097-4404-a7ab-234e98396ab2" />

ii. Change the names for capital letter ones too.

<img width="969" height="862" alt="image" src="https://github.com/user-attachments/assets/f0d3790d-17ca-4729-9f77-206a8bdada17" />

iii. Also change the location of the second control file for good practice purpose. 

<img width="1127" height="596" alt="image" src="https://github.com/user-attachments/assets/e879e15a-2d4f-4dfa-9fbd-ee0dc6397094" />


### Step 6: Create this location by opening another terminal. Do not close the editor of the pfile.
 
<img width="1136" height="587" alt="image" src="https://github.com/user-attachments/assets/5e99b0f2-c3c0-492e-acc3-d48bf3facea6" />

only create the directory don't create the file now. 

<img width="778" height="246" alt="image" src="https://github.com/user-attachments/assets/62bd55b5-b1df-44aa-a1a2-f79dd1a5f749" />

### Step 7: Next step is creating a password file. The command is:

orapwd file=orapwflipkart password=WelcomeBack#321 entries=3 force=y

<img width="845" height="236" alt="image" src="https://github.com/user-attachments/assets/587eb0e6-4a5d-4775-b721-5d926710d414" />

Password has to be complex here or it will not create the file like this.  

<img width="891" height="84" alt="image" src="https://github.com/user-attachments/assets/8888f784-c9c3-493c-ad86-f9ace52636d9" />

Entries = 3 mean that this database will have 3 users with sysdba role. Force = y means create the file by force.

### Step 8: Login to the sqlplus with the sys user and password which you just created.

<img width="734" height="182" alt="image" src="https://github.com/user-attachments/assets/d9b87d82-79b5-4eb1-a65c-47096a8c7eda" />

### Step 9: Start the database in nomount mode.

We can do that since in nomount state the database reads the spfile or pfile to create the System Global Area.

<img width="484" height="187" alt="image" src="https://github.com/user-attachments/assets/14686f39-72ca-473b-9a47-690d89ecf1b6" />

### Step 10: Run this script as a .sql file which will create the data files and redo log files

### Database Creation Script:

CREATE DATABASE flipkart<br>
MAXLOGFILES 5<br>
MAXLOGMEMBERS 3<br>
MAXDATAFILES 200<br>
MAXINSTANCES 1<br>
LOGFILE GROUP 1 ('/u01/app/oracle/oradata/FLIPKART/redo01.log') SIZE 50M,<br>
GROUP 2 ('/u01/app/oracle/oradata/FLIPKART/redo02.log') SIZE 50M,<br>
GROUP 3 ('/u01/app/oracle/oradata/FLIPKART/redo03.log') SIZE 50M<br>
DATAFILE '/u01/app/oracle/oradata/FLIPKART/system01.dbf' SIZE 1G EXTENT MANAGEMENT LOCAL<br>
SYSAUX DATAFILE '/u01/app/oracle/oradata/FLIPKART/sysaux01.dbf' SIZE 500M<br>
Default Tablespace USERS DATAFILE '/u01/app/oracle/oradata/FLIPKART/users01.dbf' SIZE 100M<br>
UNDO TABLESPACE UNDOTBS1 DATAFILE '/u01/app/oracle/oradata/FLIPKART/undotbs01.dbf' SIZE 300M AUTOEXTEND OFF<br>
DEFAULT TEMPORARY TABLESPACE TEMP TEMPFILE '/u01/app/oracle/oradata/FLIPKART/TEMP01.dbf' SIZE 200M REUSE AUTOEXTEND OFF<br>
CHARACTER SET AL32UTF8<br>
NATIONAL CHARACTER SET UTF8<br>
;

<img width="1110" height="368" alt="image" src="https://github.com/user-attachments/assets/41e9bfbb-9452-4631-b4d6-693317c1b62c" />

<img width="469" height="203" alt="image" src="https://github.com/user-attachments/assets/1e55c362-20f9-4399-af23-5367f4d5c334" />



