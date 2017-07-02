## What is the problem?
In process control systems there are several layers of abstraction.  One of these is the Supervisory Layer which is responsible for tasks such as product scheduling, process recipes, data acquisition and process modelling.

Traditionally these tasks would be executed as services on a common supervisory server.  The main drawback of these traditional implementations is tight coupling of services with global memory, shared database or linked libraries.  Furthermore data exchange between services and external processes can often be limited and complex.

## So what do we need?
We need a new extensible model that offers loose coupling between system components and a commonly supported interface for control and data exchange.  

Web services interconnected via API's are a potential solution to this problem i.e. they are event driven and support RESTFUL transactions.  They can also handle many requests asynchronously and store persistent data in a database.
 
## What we will do?
Develop a new open source model called "Kosmo", the  Kustom Open Supervisory Model.  This model will include the following components:

**Kosmo Web Service** 
* Executes the core business processes.
* Provides an API for service control and data exchange.
* Provides a web based service user interface.
* Provides UI and API security.
* Provides a database for persistent data requirements.

**Kosmo Web Scheduler**
* Allows API calls to be queued as one off, scheduled or repeat transactions.

**Kosmo Web Service Portal**
* Aggregates status from several Kosmo Web Services.
* Provides remote control of Kosmo Web Services.

## What are our constraints?
Some things we need to do:
* Make our code open source and free to use.
* Use .Net Core to maximize platform compatibility.
* Implement a RESTFUL API.





