# Profile Limit:

### Password resource type:

<img width="948" height="493" alt="image" src="https://github.com/user-attachments/assets/4435b8c8-3c98-4ce6-a8c9-a3136720df08" />


### Password Life time: 

Like in some banks in internet banking they say that the password will expire after like 60 days for security. That setting is in database level and we can set that up. 

<img width="962" height="487" alt="image" src="https://github.com/user-attachments/assets/eaa94d61-6048-4e16-bfb8-d3db848dceb5" />

This means that after 180 days the password of the user with default profile will last for 180 days. After that the user will need to change the password.

### Password Reuse Time:


<img width="962" height="487" alt="image" src="https://github.com/user-attachments/assets/7c51fba7-48eb-496a-8396-88e561826de6" />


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
