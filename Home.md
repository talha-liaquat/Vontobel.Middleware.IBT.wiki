Welcome to the Vontobel.Middleware.IBT wiki!

The solution to ensure the message delivery from a Source end-point to destination end-point. 

**Key Features**
* **Extendable Source & Sink:** Future implementations can be added without altering the framework.
* **Ensure Message Delivery** All the messages and subscriptions are storied in Database. Once the message is delivered to particular Partner, the system ensure it wont be sent again. However if required can be pushed again.

Future:
Add logging framework e.g. log4net
Implementation of different end points e.g. MSMQ, IBM MQ, Restful Services etc
To configure multiple sources & sinks via configuration file or database.

Diagrams:

**Architecture**
![Architecture Diagram](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1#G1cF7N1wopVKu8bct29JVaLNnYklvOsYZy)

