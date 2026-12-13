# Optimizer:

Its a database engine or an internal software component which takes SQL Queries, figures out executions plans for it, then chooses the most cost effective execution plan.

Its like a giant engine in a warehouse, its a shared process used by every query in the database. OPtimizer gathers the database object stats and according to those creates the execution plans based on them.  

Optimizer needs to know:-

1. Type of data
2. Data Distribution
3. Approx. number of rows
4. Null/Distinct values ~
5. Clustering factors 
