# Netwroking:

## Connect 2 virtual machines with network:

Steps to connect:

### Step 1: Change the network adapter settings to both the virtual machines to Beringed adapter from NAT. Remember NAT adapter is required for connecting to internet.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/24298752-0684-4488-b5ae-a92c7c12c74c" />

Click on settings

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/22971fc7-0701-4cc7-b3dc-494fcfcdff8c" />

***

Go to netwerk.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e8cf49b8-72d8-4e3c-98f9-c631d31010fc" />

***

And change the network adapter from NAT to Bringed Adapter.

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7eeafe43-1226-413e-af02-622df65db7c1" />

### Step 2: Start both the machines and set the network settings in both of them. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8ed45dda-eb12-4222-a980-d324951bbdfe" />

Click on wired settings.

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/9827cf64-baab-4c89-9e79-6fafac22afa4" />

***

Click on the settings icon next to wired.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/1eecc536-14d7-41d9-91c3-ceeb47652e6a" />  

***
In details click on connect automatically

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0aeb13f9-784f-4b12-a438-93056c87232c" />


***

Go to ipv4 and click on manual.

***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/8eda92e4-ea92-4763-b50c-ee112b5175b8" />

***
Now go to command prompt of windows and type ipconfig. Now find the Wireless land adapter and find the ipv4 address. Thats what we need.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/b03db1eb-4bdc-4782-8d67-6e22831815ee" />


***
No go to virtual machine and put the ip address. For example the ip address was 192.168.113.228. Put this address on the virtual machine. 192.168.113.101. Put the netmask 255.255.255.0

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/70340bd9-5d19-4ccb-8b1f-5623ab82d2aa" />


***

Then go to terminal and type ping ip address. If any output come then its working.

***


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0a69bc7f-0663-4e35-b9cd-ef808cc4cb30" />

***

Now go to the second virtual machine and do the same steps just put the ip address 192.168.113.102.

***



<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/2a69b5b4-10b5-43e8-9e0a-598ec88835f8" />


***

Do the same test in the second machine too.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/f0718b5d-48a0-4a15-9ced-bfd5f73164e6" />

### Note: If the Ip of windows changes by ipconfig then change the Ip in the virtual machine manually.

### Step 3: Now we can connect to each other machine. For example type ping the 1st machine ip in the second machine. We will get output. 

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/ad360b5b-ce30-4d60-893a-72d20ac3a404" />


***


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/04692786-5742-43c4-ac58-5a0cdba3fc0c" />

***

Now both the machine can connect to each other.


### Step 4: Now we can send files between both machines.

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/300517fc-3c7b-4105-a75e-5a837dbfbc85" />

***


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/0d85941e-03c5-4407-8ec4-97aa34f7887b" />

***


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/5ef33fdf-6ac0-48e8-ad60-cd53710be25d" />



***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e74ab082-8c3f-41da-9e71-9108ddc12549" />



***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/81536678-af2a-4e06-9739-96c9916b4ff5" />



***


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/7d05f7a1-ff13-406c-98f8-b16126ee8f6b" />


***

To send file:

scp (location and file name) user@ipaddress:(where it will be pasted)

scp /home/oracle/sc.sql science@10.172.140.102:/home/science/

To receive file:

scp user@ipaddress:(location from where the file will be copied)

scp oracle@10.172.140.101:/home/oracle/role.sql

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/6cdf19c7-b7dd-4f6c-8fca-38ce873bb32f" />


***
<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/97cf4841-0190-4701-b461-3d4d9a672f6b" />


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/54cd24e1-e4ff-4dd3-826f-cc60f3ffa4b9" />


<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/e28c0521-76be-4ab0-922b-a7e6cd50c20f" />

***