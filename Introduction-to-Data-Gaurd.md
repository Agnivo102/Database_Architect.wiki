# Data Guard:

Data guard is a disaster recovery and high availability solution. It is between standalone database and real application cluster.   

DR (Disaster Recovery) and HA (High Availability) Solution

Lets say a data center is in Kolkata. But there is a natural disaster that completely destroyed the Data center. Then what? We will lose all our data as even if there was backup, that backup also existed in that same physical computer in that same data center. Lets say a database prod1 belongs to SBI which was in a Kolkata data center. If they loose their database that means they lose all the record of who has what, who owns what assets, etc. In that scenario of natural disaster affecting the data center, oracle company can't do anything even if there was ASM, and Disk Redundancy and all that configured. Because the physical datacenter is lost completely.  

So companies will never take risk of keeping the data in one data center. So big companies have their database in multiple data centers.
Like

Data centre (Kolkata) / Data center (Frankfurt, Germany) -- prod_infosys (Infosys's database)

Remember the concepts of fault domain, availability domain.  Where database in multiple data centers of same or multiple geographical location. If one data center is affected then the other data center in the same location will work as a backup, If the problem is in the entire geographical region like power supply problem then there are other data center in different geographical region configured to be the backup. This is just like that. 

Data centre (India, Mumbai) / Data center (India, Hyderabad) -- Prod1 (SBI)

Anyway, SBI can save their data like that by keeping their database in both Mumbai and Hyderabad. 

## How Data will go from one data center and another data center:

Now we have to bring data from data center Kolkata to data center Mumbai. There is a feature called Database clone, but that will not work here, like how many times will we clone the database, and if something happens in Kolkata data center we need the data there in Mumbai immediately. Like real time data, nothing should be lost. 

Now prod1 in Kolkata data center is our primary Database currently. But if Kolkata data center falls in problem, or our database is corrupted in Kolkata data center, then we will still have our real time data in another location, then we will make the Mumbai database our primary Database. This is the benefit on Disaster recovery solution. Like if we have data guard we can configure multiple data centers so that our production database should not be impacted. 

This real time data shipping is called replication. Data is shipped from one data center to another data center in real time. There are many replication techniques like Data Guard(from oracle to oracle, from data center a on oracle to data center b on oracle), Golden Gate.

So data guard is a disaster recovery (if there is any disaster on one data center, our database will be safe in another data center) and high availability (if our database in one location got corrupted we will still not loose the system and data) and there will be no production outage in anytime. 

Now we can configure more than 2 data centres in our Disaster recovery data guard like data center 3, 4 etc. But the cost will increase then.  

## How will the system knows where to ship:

Like to ship a parcel from one place to another we need to know the destination address, similarly for data shipping we need the address for the destination data center, or we need the Ip address of the destination data center. So, the system and we need a place where can see the Ips of different data centers where the data will be shipped. So, for proper replication the data centre servers must know each other's location and their hostname (would you let any stranger enter your house, only if the stranger know your address and knows you then would you let them enter, similarly both servers must know each other's Ip address and location to facilitate bidirectional replication between them. 

### Where can we see the Ip address and hostname multiple servers from each server?

Inside the file /etc/hosts

***

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/260268db-34a2-4300-b4e1-0c314ad92e42" />

***

These  are just generic ones, as our database is not a production database with data guard, and we have no other connections, but if it was one, then we could have seen many things. /etc/hosts shows all the Ip addresses hostnames of the servers who are permitted to connect to our database server. We can see all the application servers (computer which are hosting the application like web application, desktop applications, mobile application connected to the database) which can connect to  the database servers we can see all of these from /etc/hosts. 

## Note: See the CPU hardware details of the machine powering the Linux: Use the command lscpu

<img alt="Screenshot" style="max-width:100%; height: auto;" src="https://github.com/user-attachments/assets/205a5c13-e25b-4d17-b585-94977a35ec64" />
