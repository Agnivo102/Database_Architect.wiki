# Logical Backup:

Using ExpDp (Export Data part), Restoration using Imp Dp( Import Data Part)

## Creating the directories:


### Physical:

mkdir /u01/exp_backup

### Logical:

create directory expbackup as '/u01/exp_backup';

grant read, write on directory expbackup to system;

dba_directories
