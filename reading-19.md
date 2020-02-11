Message Queues
A Queue server runs independently, and is tasked with routing events and messaging between clients.

Any connected client can “publish” a message into the server.
Any connected client can “subscribe” to receive messages by type
The Queue server has the ability to see which clients are connected

What is a message?
A message is a package of information, categorized by queue and event
queue i.e. “Database Events”, “Filesystem Events”, “Network Events”, etc

event - What event has happened
i.e. “delete, add, update, connection lost, error”, etc.

payload - data associated with the event
i.e. “record id, record information, error text”, etc.

Real Time vs Queued Messaging
In some cases, messages are simply brokered by the server. They come in, are processed and are immediately broadcast out to subscribers. 


Use Case
An API server responds to a POST request
User’s access rights are confirmed
The data is analyzed and normalized
The data is sent to the database for saving
The database “publishes” a message into the queue
Queue: DB
Event: CREATE
Payload: JSON Object containing the created record

A logging application is connected to the queue

A web based ‘dashboard’ application is running and is connected to the queue
It also subscribes to DB/CREATE

A monitor application is running and is connected to the queue
It also subscribes to DB/CREATE
When this event happens, it sends a text to all sales people alerting them that a new customer account was created.