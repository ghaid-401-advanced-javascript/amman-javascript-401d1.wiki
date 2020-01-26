The Hyper Text Transfer Protocol (HTTP) is a stateless request-response application layer protocol.
Applications built using HTTP subscribe to the client-server computing model. In the client-server computing model a host designed to provide a service is called a server. Clients are hosts that make requests to that service, HTTP is often associated with serving .html files but is also used to transfer images, videos, .json, .xml, binary executables, and much more.

HTTP/1.1 request is formatted in text and transferred using TCP. The first line of the request contains the METHOD, URL, and HTTP VERSION. The following lines are the request HEADERS. Each header is separated by a newline character. 

A header is a key value pair separated using a colon. Headers containing more than one value separate each value using a semicolon.
Safe methods ---> should only be used for information retrieval and should not change the server state.
Idempotent methods ---> mean if two identical requests are made they should get an identical response. 
Cacheable ---> means the client should be able to cache the response.

REST    CRUD
Get —-> read
Post -—> create 
Put -—> update
Delete —-> delete 