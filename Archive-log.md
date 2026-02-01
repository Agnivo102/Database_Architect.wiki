# Redo Log File: 

## Stores all the entries of DML statements run by users.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/cd3e3f36-8bc7-4350-ad37-3e572128996c" />



<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a4db4c88-846d-486a-af23-a1198c63c2bd" />


### This members are separate files which are connected logically to form this groups. These groups, they form the redolog file. Log Writter when start writing (writes every 3 seconds) it will start writing in group 1. The thing is that it will write the same content in both member 1 and member 2. When the size of all the members are full in group 1, the log writter will switch to group 2. This is called Log switch. Now if group 2 become full another log switch will occur and the log writter will swithc to group 3.

### After group 3 will become full the log writter will switch to group 1 again and over write the previous logs. Now whats the point of this if the previous logs gets deleted. So to make this work it happens like this: 

There are 3 states of a group:
Inactive
Current: It is when a group is currently written by log writter.
Active: When 

<img width="815" height="375" alt="image" src="https://github.com/user-attachments/assets/8ee6106e-1fd8-4f05-8945-efe9690e5b5f" />
