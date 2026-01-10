# DDL:

## Create:


**Create table emp1**
***

**(**
**empno number // if written like this then it will only allow value upto 13 digit number. As we don't need as many we will use number(3)**
 **ename char(10),**
**Salary number (6) // or salary(6, 2) 6 is the number of digits allowed. 2 is the allowed decimal places.**
**);**


## With char(10)

**Internally for each and every record or row it creates a space. With char 10 it will create 10 space. Each space is 1 byte. Now we store a data for example raj. This name will require 3 bytes(each character in a cell 1 byte). But the remaining 7 bytes space will be blank but it will be occupied by char 10. **

**Now this space wastage is negligible. But for example in big enterprises if 7 byte is wasted for each record then thats a huge wastage as they have trillions of record.** 

## With varchar(10). 

**This will allocate 10 space also. After entering raj in that space the remaining blank 7 bytes will not occupied by varchar2. **

**But lets say after 4 months that data is changed to raj sharma. Now this will occupy the total 10 bytes which was originally allocated to the data. But if data more than 10 bytes were entered then it will show an error. **

**This is the difference between char and varchar. Char is static while varchar is dynamic. **


## With varchar2(10). 

**This will allocate 10 space also. After entering raj in that space the remaining blank 7 bytes will not occupied by varchar2. **

**But lets say after 4 months that data is changed to raj sharma. Now this will occupy the total 10 bytes which was originally allocated to the data. But if data more than 10 bytes were entered then it will show an error. **

**This is the difference between char and varchar2. Char is static while varchar is dynamic. **

**With varchar a maximum of 2000 can be taken but with varchar2 4000 maximum can be taken.**

## Create a table:- 

**Create table emp1**
**(**
**empno number(3),**
**ename varchar2(40),**
**Salary number (6)**
**);**


<img width="409" height="222" alt="image" src="https://github.com/user-attachments/assets/9f45554d-b434-43a4-a84d-6f8ed30285b0" />


# Changing an existing table structure:-


## Add a new column:-

### Alter table emp1 add doj date;

<img width="718" height="483" alt="image" src="https://github.com/user-attachments/assets/d4f26ceb-29c2-4b19-bbbb-50835b866207" />

**A new column doj with datatype date is added. **

## Rename a column:-

### Alter table emp1 rename column salary to sal;

<img width="742" height="290" alt="image" src="https://github.com/user-attachments/assets/e988d557-b986-4b0d-9d02-a5348d5f1fc1" />

## Remove a column:-

### Alrer table emp1 drop column doj;


<img width="727" height="265" alt="image" src="https://github.com/user-attachments/assets/0c5003b5-d17b-4a03-ae2e-d5b447f34001" /


**Added it again. **

### Alter table add doj number(6);

<img width="654" height="295" alt="image" src="https://github.com/user-attachments/assets/87261894-1f9f-4eda-acfa-256b0650c572" />


**But by mistake added it as number instaed of date. **


## Modify the type of a column:- 


### Alter table emp1 modify doj date;


<img width="772" height="290" alt="image" src="https://github.com/user-attachments/assets/5f2ea8ad-8cf4-4ba9-9b71-1a5379b70371" />


**The doj column again becomes date type.**


**For rename, drop column keyword will be used. (To remember easily)**


<img width="707" height="289" alt="image" src="https://github.com/user-attachments/assets/203c904f-f3c4-482f-a415-518a22fa4cdb" />



# DML:-


## Insert data into a table:-


### Insert into emp1 (empno, doj, ename, sal) values (1, to_date('10/06/2025', 'dd/mm/yyyy'), 'raj', 236585);


**In insert command we can give the order of column as we wish. **


<img width="805" height="264" alt="image" src="https://github.com/user-attachments/assets/b167cf77-9b1b-4670-b023-a1732745e03e" />


### Insert into emp1 (empno, ename, doj, sal) values (&id, '&name', to_date('&dt', 'dd/mm/yyyy'), %salary);



**This will ask the value from user not the programmer. **


<img width="808" height="379" alt="image" src="https://github.com/user-attachments/assets/78856e03-b082-4484-8c2f-0ac684f76cf4" />



**Then user can type r and copy the command multiple times and enter a large amount of values. **

<img width="807" height="466" alt="image" src="https://github.com/user-attachments/assets/dceeb6b5-986b-424e-b576-8229ecb60c90" />


** If you open another instance of the database (another putty instance) and try to see the data inserted into emp1 with select you can't see anything. But you can see the data into the old instance where you are working. Why is that?**


<img width="1689" height="551" alt="image" src="https://github.com/user-attachments/assets/df5cb3d4-0205-4e90-b6ca-33e335e3be15" />


**Because we haven't save the changes made into the data. **

**To save the data, we need **

# TCL:

## Commit;

<img width="1678" height="545" alt="image" src="https://github.com/user-attachments/assets/ad251b20-e664-44f6-bc3c-37dd138ca18f" />


**After executing any DML we need to use commit (TCL) to save it. **

**After that we can see the data in another instance. **

**Lets insert another value**

<img width="1687" height="556" alt="image" src="https://github.com/user-attachments/assets/61392cdd-a763-494c-babf-d2e77bc5cdde" />


**Alter table emp1 add deptno number(4);**

**Then added a new column. But without committing the new reocord and the altered table structure will show in the new instance **


<img width="1681" height="555" alt="image" src="https://github.com/user-attachments/assets/20378029-f129-435e-878c-794c7c5d2cad" />


### Because DDL is auto commit. DML is not auto commit. 

**Here after DML commit we used DDL. So it auto commited the changes without manually commiting it. **

### Insert into emp1 (empno, ename) values (5, 'dominic');

**After this the rest 2 columns will have null value in that record. This is how we insert null. **


## Update a record

### Update em1 set sal = 55000;

**If this is the sql then it will update the field salary in all the records. **


### Rollback;


**This TCL is like undo for windows in database. The changes make after the last commit it will undo the database upto the last commit. Committed changes cannon be rollback. **


### Update emp1 set set sal =55000 where empno = 4;

**This will only changes the required row. **


<img width="1022" height="727" alt="image" src="https://github.com/user-attachments/assets/f041fcc7-dbb9-422e-8742-b199fd626f14" />


### Delete from emp1 where empno = 3


<img width="733" height="391" alt="image" src="https://github.com/user-attachments/assets/6f093c2e-3aa1-47f5-9951-10feaba1a2ac" />


<img width="747" height="425" alt="image" src="https://github.com/user-attachments/assets/c777b5ac-d847-4638-8aad-d7b6e7240275" />


**Will delete the maching records. **


### Truncate table emp1;

**Will delete all the records from the table. **

### Truncate is a DDL statement which is auto commit. This cannot be rollback. 


# Now lets create a script for creating a table.

**Exit the sql temporarily with  ! **

## Create a file and edit it. The file will have extension .sql

<img width="817" height="157" alt="image" src="https://github.com/user-attachments/assets/856d10cc-9f49-4cc8-b674-c86a67c58885" />


**Write the create statement for a table**

**Then write the insert statement**

**(During writting insert if you dont write the columns in () then it will just insert in the default order so you will have to do it in default order.)**

**Write a select statement. **

**Now type exit and return to the sql. Then write**

@/home/agnivo/filename.sql (@path of the file)

<img width="817" height="279" alt="image" src="https://github.com/user-attachments/assets/5032eb5c-809d-4fb2-ae5d-9cc3cbd34ec9" />


This will execute the script.


# There are 3 types of constraints:
## I. Primary key
## 2. Unique
## 3. Foreign key

**To restrict insertion of data into a field we use constraints. **


**Constraint is use to restrict the entering of data in a field.**


### Primary key constraint and unique key constraint is both are almost same that both don't allow duplicate values. The only difference is that primary key constraint also don't allow null value which unique key constraint allow.
**To create a primary key constraint during table creation:**

**create table emp1**
    **(**
    **empno number(3),**
    **ename varchar2(40),**
    **sal number(10, 2),**
    **constraint cname primary key (empno)**
    **);**

**cname is constraint name and it can be any name.**

### Remove a constraint:

**alter table emp1 drop constraint cname;**


## Add a constraint after table creation:

**alter table emp1 add contraint cname2 primary key (empno);**


<img width="975" height="701" alt="image" src="https://github.com/user-attachments/assets/8b1026ec-dc5b-4cb8-8b77-dd5b291590b8" />


<img width="955" height="486" alt="image" src="https://github.com/user-attachments/assets/d679dfbe-cf92-4c9f-a852-57780cff8c36" />




<img width="1269" height="610" alt="image" src="https://github.com/user-attachments/assets/83dc9417-106e-4707-a69e-c4e27de481db" />

<img width="1196" height="685" alt="image" src="https://github.com/user-attachments/assets/6f4f2412-3032-4b0f-ad81-9668cda7d2bb" />
