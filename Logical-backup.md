# Logical Backup:

Using ExpDp (Export Data part), Restoration using Imp Dp( Import Data Part)

## Creating the directories:


### Physical:

mkdir /u01/exp_backup

<img width="439" height="87" alt="image" src="https://github.com/user-attachments/assets/6bb925e6-a3c2-424e-85e5-77bc0b4dcdd7" />


### Logical:

create directory expbackup as '/u01/exp_backup';

<img width="495" height="73" alt="image" src="https://github.com/user-attachments/assets/6e557174-aed1-432d-9f74-985007ac0173" />


grant read, write on directory expbackup to system;

<img width="522" height="89" alt="image" src="https://github.com/user-attachments/assets/5a8227f7-d08a-427b-b7ca-e67db3ff8dba" />


dba_directories

<img width="666" height="148" alt="image" src="https://github.com/user-attachments/assets/a38fb329-d433-4882-8dba-a02481342f58" />

<img width="777" height="632" alt="image" src="https://github.com/user-attachments/assets/85c06764-8bcb-479d-bc70-cf92b8ebd898" />


