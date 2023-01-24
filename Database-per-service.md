# Overview

Services must be loosely coupled so that they can be developed, deployed and scaled independently.

Keep each microservice’s persistent data private to that service and accessible only via its API.

The service database is effectively pat of the implementation of that service. It cannot be accessed directly by other services.


# Conditions/ Constraints 

No shared DB among different Microservices.

# Benefits

Ensures that the services are loosely coupled.
Each service can use the type of database that best suited to its needs.
Each database can scale independently.
If one of the DBs went down, this would not affect other services.

# Challenges

Implementing transactions that span multiple services is not straight forward - Saga can help.
Implementing queries that join data is now in multiple databases (challenging)- CQRS, API composition can help.


# Use case(s)


Use case 1: E-Commerce (Order and Payment services).
Order has its own DB.
Payment has its own DB.


**_TODO:: More use cases can be added_**


# Links

https://microservices.io/patterns/data/database-per-service.html
https://medium.com/design-microservices-architecture-with-patterns/the-database-per-service-pattern-9d511b882425
