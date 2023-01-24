

# Overview

Command and query responsibility segregation (CQRS) is a programming design pattern that treats retrieving data and changing data differently.

DB(s) for writing -> Fully optimised for writes.
DB(s) for reading -> Fully optimised for reads.


# Conditions/ Constraints 

A method working with data is only is only allowed to perform one of two tasks. A method can either retrieve information or it can modify it.
Microservice(s) for reading/ retrieving data for DB, Microservices for writing data to DB.
Read and Write cannot be optimised together. For example, to speed up the reads, indexes to be added which will slow down the writes. Removing indexes will speed up he writes but slow the reads.
Syncronization jobs from DBs of write to DBs of read (Replication). This can be via and Event Handler, or DB triggers & procedures.

# Benefits

Simpler command and query models. Read & Write have different concerns.
Higher/ better throughputs.
Flexibility to choose DB for view (ie: Write DB is SQL while read can be NoSQL).
Easy to scale.

# Challenges

Replication delay (slow synchronisation).
Extra complexity.
Code duplication.  

# Use case(s)

Use case 1: Netflix
Adding movies/ series.
Reading/ retrieving content.
Adding new items will be synchronised with the reading DBs that the end user will use to watch.

**_TODO:: More use cases can be added_**


# Links

https://martinfowler.com/bliki/CQRS.html  
https://youtu.be/pUGvXUBfvEE