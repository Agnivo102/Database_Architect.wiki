# Profile Limit:

### Password resource type:

<img width="948" height="493" alt="image" src="https://github.com/user-attachments/assets/4435b8c8-3c98-4ce6-a8c9-a3136720df08" />


### Password Life time: 

Like in some banks in internet banking they say that the password will expire after like 60 days for security. That setting is in database level and we can set that up. 

<img width="962" height="487" alt="image" src="https://github.com/user-attachments/assets/eaa94d61-6048-4e16-bfb8-d3db848dceb5" />

This means that after 180 days the password of the user with default profile will last for 180 days. After that the user will need to change the password.

### Password Reuse Time:


<img width="962" height="487" alt="image" src="https://github.com/user-attachments/assets/7c51fba7-48eb-496a-8396-88e561826de6" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/bc96d768-4198-4767-9082-d00fcf3549d0" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/414770ea-b05f-4524-8b40-12dde9aa43ff" />



***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/f2a36d8c-85a7-4216-8039-e49e4b4a48aa" />


***


<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/56823323-78c5-43c6-b3bc-9639cc8278cf" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/1d61cadc-e979-42c3-9651-32c3bf57de5a" />



***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/3d9e5120-62cf-445a-8e7c-7164534bf6cd" />



***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/f8ac2587-2e87-49c6-bb1b-2d3287459b7c" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/4492d81a-3ded-46aa-adf9-d97ca5ce6cf0" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/a9d7f0e4-4da1-41d1-8791-bfe8574d7fbe" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/86858fb7-174d-4b19-9064-9f85e7939282" />


***

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/44cc117d-b59f-4b0b-a5f2-d88c123f72fd" />



***

### Failed Login attempts:

<img width="945" height="488" alt="image" src="https://github.com/user-attachments/assets/0532173c-deba-4bc4-b37a-07f3d563eef0" />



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

<img width="482" height="236" alt="image" src="https://github.com/user-attachments/assets/5f7cc842-64e6-4493-898e-4dfec31fdbf2" />

The parameters which we have not given any value has been set to default. We can choose to give values to parameters of our choice as per our requirements. 

<img width="944" height="497" alt="image" src="https://github.com/user-attachments/assets/2c868881-b86c-44ba-8992-2f2643d1b2d2" />

<img width="616" height="143" alt="image" src="https://github.com/user-attachments/assets/81920cba-0fb0-421f-a73f-63ab43cc6ef7" />

<img width="651" height="218" alt="image" src="https://github.com/user-attachments/assets/d5e2850e-6c2a-4ebe-8fbf-3cb8e25a443a" />

<img width="660" height="367" alt="image" src="https://github.com/user-attachments/assets/bf9a24fc-ef4d-4726-a033-0077a40f6d36" />
