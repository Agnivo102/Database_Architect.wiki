We don't restore undo data file in industry. 

Incremental Backup:

Incremental Differential Backup:

<img width="620" height="454" alt="image" src="https://github.com/user-attachments/assets/27c5aefa-1b34-4daa-bb16-c0d24f50264d" />




Incremental Cumulative Backup;

<img width="575" height="446" alt="image" src="https://github.com/user-attachments/assets/4bc72698-f51f-483f-bd33-4973e7a7a7e6" />


backup incremental level 0 database;

backup incremental level 0 database tag 'Level 0'; (Add a tag to the backup to know which backup is which)

v$backup_set_details: A view to check about the backups taken from database.

select incremental_level, to_char(start_time, 'dd/mm/yyyy HH24:mi:ss'), to_char(completion_time, 'HH24:mi:ss'), pieces, status from v$backup-set_details;
