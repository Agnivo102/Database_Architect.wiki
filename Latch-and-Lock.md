# Latch and Lock:

In real world our door have latch which is a temporary lock where others can open the door without the key and permanent lock where one cannot open the door without the key other than something like breaking in. 

The same concept is applied in our database. 

**Note: To update a specific row using where clause need both the update and select permission on the object. That the reason this error is showing when I am trying to update a record even though I have already given the update privilege to this user.** 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ab8d04d9-73e9-4199-9775-08426178c15b" />

If I used only update statement without the where clause then it wouldn't cause the error. But as I used where clause I also needed the select privilege also. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1d676b07-b4ee-45fd-b91b-ced78ae3c06f" />

See now this works. 

## Lock applied on a data block:

We know that when an user does a dml transaction which involves a changing an already existing data block like update, this is what follows:

**I. The server process copies the data block into database buffer cache and a lock is applied on the original data block.**

**II. The value of the original data block is copied to undotds.dbf datafile and the address of that data file is put in place of the original data block. Therefore when another user do a select statement on that specific record the old record from the undotbs.dbf datafile is taken to the database buffer cache and is displayed. This is how read consistency is maintained.**

**III. Now this lock remains until the transaction is completely i,e the user do a commit or rollback or run a DDL (like alter) on the object (as DDL is auto-commit).** 

Now the question is when this lock is applied can another user do an update on the locked record.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6f9750ae-29ce-49ce-b812-6d58c6c8959f" />

I do an update on the employees table on the record of id 105 and didn't commit so it remain locked. Now I login as another user and tried to do another update on the same record id 105. See the cursor is stuck. 


**For the information the lock is applied on the record (row) level not at the object level. So I could run an object statement on a different row (id 102) and it got updated. But see when I tried to do an update statement on the locked row (id 105) the cursor is stuck.** 


Now this can happen. An user forgot to commit or rollback after doing a transaction. Its an human error. It can happen that the user that forgot to complete the transaction is of different time zone and many more. If this happens then another user tries to do an update on the same record their query will get stuck for a indefinite time. They will come to dba in that time. 

### Now DBA can check which user has locked the record through this 2 dynamic views v$lock and v$session. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cf73b0aa-cf47-4d20-89df-1bc22d12fd83" />

Now when an user logins they generates a session which are identified by session id. We can see which user through which session is blocking the query. 



Now after finding that out we can kill that session using this command. 

Alter system kill session 'sid,serial id';

### Important: But remember before doing this always inform the upper management and the bussiness users about this situation. See if we kill that session that user's incomplete transaction will be deleted. We don't know what is the sensitivity of the transaction that user did and what is the repercussions of it being deleted. Like it can be crutial bussiness data which the original user has updated and if we delete that then it will be our responsibility. So always, always inform the higher management of the situation before doing this and get their written approval (written officially maybe in email, not verbal). Only after getting the approval the run the command.
