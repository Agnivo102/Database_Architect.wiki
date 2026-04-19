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
