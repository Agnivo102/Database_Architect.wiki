# Delete a logile member:



<img width="707" height="164" alt="image" src="https://github.com/user-attachments/assets/79b65c95-f7a8-4953-bd5c-ac6fe4718661" />

## We cannot delete the current logfile member.

<img width="1413" height="402" alt="image" src="https://github.com/user-attachments/assets/e054849c-8626-4800-8f24-0db8f5e61660" />

alter database drop logfile group 2;


# See the sequence of the archived log.

select name, value, 


**Logical                            Physical**<br>
**Database                                   **<br>
**Tablespace                        Data File**<br>
**Segment                                    **<br>
**Extends                                    **<br>
**Oracle Data Block                          **<br>
**                              OS Data Block**<br>



select file_id, file_name, tablespace_name, bytes/1024/1024 'MB", status from dba_data_files;

seze of database