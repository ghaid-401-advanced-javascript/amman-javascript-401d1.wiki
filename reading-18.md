Web Sockets
A communication Protocol which provides bidirectional communication between the Client and the Server over a TCP connection, WebSocket remains open all the time so they allow the real-time data transfer. 

Socket.io
It is a library which enables real-time and full duplex communication between the Client and the Web servers. It uses the WebSocket protocol to provide the interface. Generally, it is divided into two parts, each of which use WebSockets

Client Side: it is the library that runs inside the browser
Server Side: It is the library for Node.js

With TCP, you connect directly to a server with a keep-alive type of connection.
With Socket.io, you connect to a server over HTTP. 

Standard node events are sent with emit() and received with on() … Socket.io uses the same methodology/terminology.

In an event driven node app, the entire app is in memory, and (through a common event pool), all parts of your application can emit and hear events, communicating with each other.