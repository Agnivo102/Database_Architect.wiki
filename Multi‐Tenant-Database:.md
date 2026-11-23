# Differentiate between multi-tenant and standalone database:

In a server there are many databases, we can't remember which is which. So we need to  differentiate them. We can do this by using **show pdbs**

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d9823169-fa28-4eaf-89a7-d4befbaabb21" />

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b76450b1-1086-4695-966f-93c688c881f9" />

***

First one is a multi-tenant database, and it showed output with show pdbs, the second one is a standalone database and it didn't show any output. We can use this to differentiate them.

# Find alert log from database prompt if we don't have access to the /u01:

