# Computer in its fundamental:

The hardware which is a set of electric pathways which does the calculation, a memory which only holds data when the machine is working and a hard disk which stores data all the time even when the machine shut down. 

# Comparison of database architecture with real world scenario:

To compare a working database in real world we need to visualize a shop. What does a shop has - it has the things they sell, people who does the work and many different records like a record to keep track of their investory, records to track their daily sales etc. A database is much similar to that. 

## Server Process:

Imagine we went to a shop and ask the shopkeeper of their assistant that we need this thing. So first they will looo at our request and determine whether their shop has this thing or not, if they have then they will determine whether they should sell this thing to the buyer or not. If all these checks have passed they will search their shop for the thing. If they find it they give us the goods. If they don't find it they go to their warehouse and bring the goods from there to give us. Its same as to how server process works. For example we run a select statement, the server process after doing the syntax check and sementic checks (similar to how th3 shopkeeper will check) will go to optimizer which will first search the database buffer cache, if they find it then they give user the output, if ot doesn't then it will go to the data files and bring the required data block to give the user the details. 

## Instance:

The literal meaning of instance is like a specific case. In database the instance is the fusion of System Global Area and Background processes. 