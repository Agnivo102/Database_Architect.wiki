# Teams in an Industry:

### Application Team: 
The ones who design, create, manage, maintain, tune the applications which connects to the database and is used by the business for their customers.

### Database Team:
The ones who design, create, manage, maintain, tune the database and is used by the business to hold data for their customers and their business.

### OS Team or System Administrator:
The ones who design, manage, maintain, configure, tune the OS itself on which the entire system run and is used by the business to host all their application and databases everything. 

### Storage Team or Storage Administrator:
The ones who design, create, manage, maintain, tune the storage devices which contains the business data, and these storage is used by the database.

### Network Team or Network Administrator:
The ones who design, create, manage, maintain, tune the network devices which connects the application, database and other components of the system with each other. 

### VM Team:
The ones who design, create, manage, maintain, tune the Virtual Machines, the type 1 hypervisors if its a on-premise server, which houses the applications and databases over the hardware on a server,

And some more. 

## Structure in each Team:

All Teams each have a solution architect who design their own component and direct the developers and administrators, developers who create the component and tune them, admins who manages the component etc. And over the solution architect over each teams there is a system architect who design the whole system and guides the solution architects of each team. 

# Who does Performance Team:

All these teams together tune a system. Performance Tuning is not just a Database Administration only thing, as I said before a production database doesn't exist in a vacuum, it has many application, many data pipelines and automated processes connected to it. So if there a performance issue it may not be related only to database, it can also be a connection issue between one application and database, or an application is creating deadlock many times etc. All these things will slow down the database, so to tune it, its a application team and database teams joint operation, similarly if its a OS configuration which is affecting the performance of the system then it will be DB Team + OS Team. It can also be joint operation of all the teams.

 
# An example problem:
We used to take an incremental level 1 backup and it used to take 1 hour to take. Now its taking 10 hours. 15 hours to take. Why? This is taking up unnecessary resources like CPU, RAM. An SQL which normally take 2 seconds to execute, now its taking 3 minutes. We need to correct this performance issue. How will you correct this problem?

Now the answer why its taking this huge time is because of Full Table Scan (FTS). Level 1 backup is taking the backup of the data blocks which changed since the last level 1 or if no level 1 is there, last level 0. 

LAST LEVEL 1 (1000 Blocks got backed up)<br>
After that 426 Blocks changed.

So how does the database engine will know which blocks changed?

The answer is Full Table Scan. Here's an example how will we do it:
<pre>
Yesterday BAG: 3 BANANA, 4 ORANGES, 1 APPLE
Today BAG    : 4 BANANA, 2 ORANGES, 3 APPLE
</pre>

See the earlier example, after yesterday the content of the bag changed. How will I know how the bag's contents changed today?

I need to check the bag fully and then compare today's contents with yesterday's contents. 

Similarly the database engine also need to check a table completely or do a Full Table Scan, then compare the current data blocks with the previous backup's data blocks to know what things are changed. Then those changes are only taken as a backup. 