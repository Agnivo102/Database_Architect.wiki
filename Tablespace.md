# Delete a logile member:



<img width="707" height="164" alt="image" src="https://github.com/user-attachments/assets/79b65c95-f7a8-4953-bd5c-ac6fe4718661" />

## We cannot delete the current logfile member.

<img width="1413" height="402" alt="image" src="https://github.com/user-attachments/assets/e054849c-8626-4800-8f24-0db8f5e61660" />

<img width="1431" height="390" alt="image" src="https://github.com/user-attachments/assets/c6566bbe-b39a-44cc-8dce-25e303d01a78" />


**alter database drop logfile group 2;**

<img width="1409" height="341" alt="image" src="https://github.com/user-attachments/assets/b0ace371-116d-4c73-ab38-9f12a4dba211" />


# See the sequence of the archived log.

select name, sequence# from v#archived_log;

<img width="621" height="764" alt="image" src="https://github.com/user-attachments/assets/5de658c1-81a4-47e0-8e2f-38c3ad2ada9a" />



**Logical                            Physical**<br>
**Database                                  .**<br>
**Tablespace                        Data File**<br>
**Segment                                   .**<br>
**Extends                                   .**<br>
**Oracle Data Block                         .**<br>
**                              OS Data Block**<br>



**select file_id, file_name, tablespace_name, bytes/1024/1024 'MB", status, online_status from dba_data_files;**

<img width="1051" height="294" alt="image" src="https://github.com/user-attachments/assets/e3a190bb-8036-43ae-b8c4-23c321a8de89" />


# Size of the database:

<img width="488" height="97" alt="image" src="https://github.com/user-attachments/assets/6ad3ddc9-304b-4b6e-9241-d17baddf1bbd" />


