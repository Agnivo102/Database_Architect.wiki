# Incomplete Recovery:

Like for example we have created a table some hours back and it got deleted by mistake. We can then restore that by recovering our database as it was before the time of deletion. We need to know when the table got deleted and we can use that time to restore our database as it was 1 second before. 

When we commit the background process CKPT takes the SCN number of the time of commit and put it in the header of datafile. We can use that for the recovery. 

