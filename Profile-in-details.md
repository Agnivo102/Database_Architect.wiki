# Profile Limit:

### Password resource type:

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4435b8c8-3c98-4ce6-a8c9-a3136720df08" />


### Password Life time: 

Like in some banks in internet banking they say that the password will expire after like 60 days for security. That setting is in database level and we can set that up. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/eaa94d61-6048-4e16-bfb8-d3db848dceb5" />

This means that after 180 days the password of the user with default profile will last for 180 days. After that the user will need to change the password.

### Password Reuse Time: (?)


Sometimes in case of internet banking or others etc there is a setting that tells use that we cannot reuse the password we used last time. This setting is also a database level setting. It tells that user can't use the same password used last time. Here is the value is unlimited. But if the value of this parameter is 3. Then it would mean that user can't use the same password it used last 3 times. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7c51fba7-48eb-496a-8396-88e561826de6" />


***
### Password Reuse Max: (?)

This parameter value indicates maximum amount of times a specific password can be reused. This paramater works in tandem with the Password Reuse Time to make the database more secure. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bc96d768-4198-4767-9082-d00fcf3549d0" />


***

### Password Verify Function:-

This makes sure any weak cannot be used for an user. Here the value is null but if it was not null then we cannot create an user account with password like 1234. We would have to give a strong password with certain standard.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/414770ea-b05f-4524-8b40-12dde9aa43ff" />



### Password Lock time:

Suppose an user account get locked. The value of this parameter will indicate how much time will that account remain locked. 

For example the value is now 1. That means this account will remain locked for 1 day. Then it will get unlocked automatically. Other than that the dba can unlock the account with the command alter user name account unlock. But only the dba can do that. The account will unlock only after 1 day. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f2a36d8c-85a7-4216-8039-e49e4b4a48aa" />


### Password Grace Time:

After an account's password cross its password life time the database provides the user some extra grace time to change the password. After that the account will get locked. The value of this parameter indicates how much grace time will be provided to the user. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/56823323-78c5-43c6-b3bc-9639cc8278cf" />

### Sessions per user:

This parameter value indicate total how many concurrent session an user can create. For example the value is 2. That means that user can connect to the database, open another terminal and connect to the database again. That it can do at the same time. But if the user try to login in another terminal at the same time then it will not allow to do that. It will only allow 2 sessions at the same time.


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1d61cadc-e979-42c3-9651-32c3bf57de5a" />


### Cpu per session:

This parameter value indicates how much time the CPU will give to the user in a single session. For example the value is 4000. That would mean the CPU will give 4 mins approx to the user in a single session. If the user runs a query which will take more than 4 minutes that query will automatically gets killed. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/3d9e5120-62cf-445a-8e7c-7164534bf6cd" />

### Cpu per call:

This parameter value indicates the same as Cpu per session but instead of doing it in session level ot does that in query level. For example the value is 2000. It means the CPU will allocate a max 2 mins approx for that user per query. If that user runs a query which will take more that 2 mins that query will gets automatically killed. 


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f8ac2587-2e87-49c6-bb1b-2d3287459b7c" />

### Logical Reads Per Session:

This parameter value indicates the total number of data blocks which can be read in one session of that user. If the query run by that user need to use more data blocks than the limit mentioned in the parameter value then that query will be killed automatically. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/4492d81a-3ded-46aa-adf9-d97ca5ce6cf0" />

### Logical reads per call:

This parameter value indicates the same thing as Logical reads per session but instead of doing that session level ot does in query level. For example the value is 6000. It means that maximum 6000 data block reads are allowed per query by that user. If the user runs any query which exceeds that limit then that query will be automatically killed. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/a9d7f0e4-4da1-41d1-8791-bfe8574d7fbe" />

### Idle time:

If an user remains idle for sometime that user gets disconnected from the database. This is done to keep resource wastage to a minimum. This parameter value indicates how much time the user can remain idle before getting disconnected from the database. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/86858fb7-174d-4b19-9064-9f85e7939282" />

### Connect time:- 

After a certain amount of time a session of an user automatically gets disconnected whether the user is idle or not. This parameter value indicates after what amount of time the user will gets disconnected after starting a session, its maximum connection time. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/44cc117d-b59f-4b0b-a5f2-d88c123f72fd" />



### Failed Login attempts:

This parameter value indicates after how many attempts of failed login will the account gets locked. Here the value is 10. Which means after 10 times for failed logins the account will get locked. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0532173c-deba-4bc4-b37a-07f3d563eef0" />



## Creating a profile:

**create profile mgr**<br>
    **limit**<br>
    **PASSWORD_LIFE_TIME 10**<br>
    **PASSWORD_REUSE_TIME 5**<br>
    **PASSWORD_REUSE_MAX 3**<br>
    **PASSWORD_VERIFY_FUNCTION verify_function_11G**<br>
    **PASSWORD_GRACE_TIME 3**<br>
    **IDLE_TIME 5**<br>
    **SESSIONS_PER_USER 1**<br>
    **CONNECT_TIME 60;**

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5f7cc842-64e6-4493-898e-4dfec31fdbf2" />

The parameters which we have not given any value has been set to default. We can choose to give values to parameters of our choice as per our requirements. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2c868881-b86c-44ba-8992-2f2643d1b2d2" />

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/81920cba-0fb0-421f-a73f-63ab43cc6ef7" />

Due to the password verification function verify_function_11G we can't create an user with a weak password. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/d5e2850e-6c2a-4ebe-8fbf-3cb8e25a443a" />

And due to the session per user limit set to 1 we can't create con current session at all. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/bf9a24fc-ef4d-4726-a033-0077a40f6d36" />
