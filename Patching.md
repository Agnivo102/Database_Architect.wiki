### Database Version:

If interviewer asks can you tell me what is the version of the database. When we connect to the database using sqlplus we can see a version right.
**19.3.0.0.0**

This is this database version.

19 is major version or Database release version, 3 is release version or release update version (RU), 3rd. 0 is release update revised (RUR), the others are not that much important.

There is also a view **v$version**, which we can use to see the database version.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3caa1d4d-b651-4d94-aae8-11f193fe824d" />

#### So what is a patch:



So in a software or a product there are these things which are there:

1. **Patch**
2. **Bugs**
3. **OPatch**
4. **opatch**
5. **Isinventory**
6. **Ispatches**
7. **Patching**



Now in a database we can have many problem. Below are some reasons for the problems:



**Reason for the problems with the database:**

**==========================================**

1. Security
2. Performance Issue
3. Shutting down immediately
4. Backup is running for longer time
5. Storage may be reason
6. Memory can be problem



These problems is known as bugs.



If we find a bug, which cause problems on the database and the DBA or the senior DBA and the management can't solve them by, then we have to go to Oracle the compny for help because of course we are using their product. Oracle provides the fixes of these problems in the form of a patch.



Companies have a Research \& Development Team who is continuously trying to improve the product. Oracle also have that. They are constantly trying to improve a product and correct the bugs they have. So,



**Security or any bug  ======> R\&D (improve product) ===> 234535332 (Patch), it is the fix of the bug**





Now a patch is a fix of a specific bug or many bugs.



Now where exactly is the patch present in the server. Its in oracle home location.



cd $ORACLE/HOMEE

inside here the OPatch directory there is a executable file opatch (the directory is the capital letter OPatch and the file is small letter opatch)



##### OPatch vs opatch:



Now OPatach is an utility tool to apply the patch. Like RMAN, a utility tool which helps us take physical backup, OPatch is also an utility tool which helps us apply a patch, without that we can't do this. opatch is the actual patch or the changes in the oracle application.



We can see the latest patch applied on the database using the executable file opatch inside the OPatch directory inside the Oracle Home location.



./opatch lsinventory



<pre>

There are 1 products installed in this Oracle Home.



Interim patches (2) :



Patch  29585399     : applied on Thu Apr 18 12:51:33 IST 2019

Unique Patch ID:  22840393

Patch description:  "OCW RELEASE UPDATE 19.3.0.0.0 (29585399)"

\&#x20;  Created on 9 Apr 2019, 19:12:47 hrs PST8PDT

\&#x20;  Bugs fixed:








Image:



See we can see the bugs fixed by this patch.







Now my data was not even created at 2019 but it still showed 9 Apr 2019 as the patch applied in this time. Now this is a patch which is already applied in the 19.3.0.0.0 release update version of oracle, oracle internally released this in 9th April, 2019. Oracle does this quarterly releasing a new Release update version.



April 2019 : Version 19.3

July 2019 : Version 19.4

October 2019 : Version 19.5

Jan 2020 : Version 19.6

April 2020 : Version 19.7

........



This way oracle release new release update version for their product.



This command will give the shortened version of patch details. /u01/app/oracle/19.0.0/dbhome\_1/OPatch/opatch lsinv | grep desc

**ARU platform description:: Linux x86-64**
**Patch description:  "OCW RELEASE UPDATE 19.3.0.0.0 (29585399)"**
**Patch description:  "Database Release Update : 19.3.0.0.190416 (29517242)"**



See 190416 from this number we can get the info on the release date of this Database Release Update.

19 means 2019, 04 means 4th month or April, 16 means 16th. The date will be 16th April, 2019.

