## What Are WebSockets?
* Communication between a client(browser) and server
* Bidirectional 
* Allow real-time data flow

***
WebSockets allow continuous communication without the client needing to make additional requests. How does that work? When a client triggers a request to the Server, the connection persists and waits for either the client or server to terminate the request.

Socket.io is a library which enables real-time and full duplex communication between the Client and the Web servers. It uses the WebSocket protocol to provide the interface. 

Socket.io uses the same methodology/terminology as standard node events; sent with emit() and received with on()

In an event driven node app, the entire app is in memory, and all parts of the application can emit and hear events, communicating with each other. However, no outside application can participate in these events natively.

With Socket.io, events are shared between ‘disconnected’ participants. Through a mediator (server), clients connect, emit events, and respond to events from the server. 

