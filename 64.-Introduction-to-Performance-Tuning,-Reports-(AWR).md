# Performance Tuning:

Imagine we are using Amazon application and there is some problem with the application, the end user will raise a problem, it will first go to the application team, they will route it to the Database Team.

The steps to perform then: Performance issue -- > DBA -- > DB/concetion -- > AWR.ASH.ADDM.SQT Generate -- > Analysis -- > Troubleshoot/recoomendation/fix -- > DB is ruuning fine.

# Report(Performance Issue):

When we are sick what is our first step:

We will go to the Doctor -> The Doctor will do a checkup -> Generate a report -> Provide the cure

So when the database has a problem that will also our be our step to correct it. We need to generate a report. A report will give end to end details of what is happening in the database. Alert Log will not work here as it stores the errors in the database, but performance issue like slowness etc are not errors, so report is important. It will details of everything happening in the database


## 1. AWR:

The most popular report, when there is a problem with the database any performance issue, we will generate this report. This stands for Automatic workload repository.

### How to generate AWR Report:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e4a31e60-0170-4e48-bc6c-7d01ce7c9ded" />

2. ASH
3. ADDM
4. SQL TUNING ADVISORY
