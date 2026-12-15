# Synonym:

So, what are synonyms and database? Synonyms| and database is just as it sounds. It just creates a synonym for a table, like it just create a alias or a different name for a table. This is for two purposes. One is for security purpose. We don't, in situations where we
don't want a user to know the actual name of the table or actual schema name, we can create a synonym and they won't see the actual table name and they just do the queries on the table through the synonym. That enforces the security.

Another purpose is to shorten the time. In a production database, sometimes the name of the table and the schema name are too much big, like it sometimes take two lines to write it. So, to shorten that, we can create a short synonym and that would shorten the time.

There are two types of synonyms one is public synonyms second is private synonyms public synonyms is the synonym is available for every user in the database who has the access and private synonym is for a specific user like we have to create the synonym for a specific user then we have to do it so synonym works just like a similar to a view like that user doesn't need the access to the base table but if they have the access to the view they can query the base table and base tables or tables here so synonyms is also like that like we need to give the access like for public synonyms we need just to give given user an access to the public synonym like access to select insert delete or update but the user doesn't need the access to the base table to do to run any queries on it but for private synonyms the in that case the user does with the access to the waste table.

## Public synonym:

```sql
create synonym syn for hr.emp;
```

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2b1e98fd-33e7-42ac-b8bc-ff4be2507da1" />

***

See the details of the synonym:
```sql
select OWNER,SYNONYM_NAME,TABLE_OWNER,TABLE_NAME from all_synonyms where TABLE_NAME='TABLE NAME';
```
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/c5082d30-e49f-4c03-8e1a-7ab1b4d450ff" />

***

Here I used the owner of the table itself to create the synonym, I can also use another user to create the synonym.


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4e8b1d70-12cc-4235-9e5f-fb8e590f33f7" />

***

See this, I created an user t, granted create session, create synonym privilege and then connected to it by 

### Important note: conn user/password@tnsname

conn t/t@prod1[as its s multi-tenant environment, remember this in a pdb conn user/password@tnsname, or it will give an error because if you remember the architecture the user only exist inside the specific apartment (pdb), outside of it in the main buillding (cdb) that user donesn't exist.

Anyway then tried to create the synonym of another owners table it showed insufficient privilege. Now.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d08dd728-d417-4c75-b8ab-776816a0eefc" />

***

Did you notice a thing? I granted a role dba using a different user other than sys, thats because I granted dba role to st user before.

### Grant any role system privilege:

Remember the admin options. An user can grant any role and any system privilege if they were granted the role WITH ADMIN OPTION (https://github.com/Agnivo102/Database_Architect/wiki/28.-(Important)-Oracle-Database-Architecture-(Users-(Show,-Create,-Delete),-Privileges-(types-(System,-Object),-Show-privileges,-Granting-a-privilege,-revoking-a-privilege-))#admin-option: see this for recap). But with dba role it has a system privilege GRANT ANY ROLE. The GRANT ANY ROLE system privilege acts as an administrative bypass. It allows a user to grant any role in the database—including DBA—to any other user, even if the grantor was never granted that role directly or received it without WITH ADMIN OPTION.

***

Anyway, i granted the t user dba role, and it allowed that user to create a synonym on the table