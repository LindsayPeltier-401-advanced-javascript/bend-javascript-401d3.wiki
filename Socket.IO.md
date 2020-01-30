## Namespaces and Rooms

One feature of Socket.IO is the ability to apply a “namespace” to sockets. A namespace is basically the same as an endpoint. This is a very valuable tool that helps to organize and separate resources. 

Each namespace emits a connection event that receives each Socket instance as a parameter, and to set up a custom namespace, you can call the `of` function.

**Remember:** Namespaces are created on the server side. But they are joined by clients by sending a request to the server.

Rooms are "subchannels" of the namespaces. Rooms are purely a server-side construct and the client knows nothing about them. This means that users cannot join a room from the client side. It has to happen on the server side. For this to happen, you need to emit a socket with the room you want to join as data , and in the server you listen to this socket and call socket.join() with the name or the id of the room that has been sent.

Here's a great [example!](https://gist.github.com/crtr0/2896891)

`client.js`
`// set-up a connection between the client and the server
var socket = io.connect();

// let's assume that the client page, once rendered, knows what room it wants to join
var room = "abc123";

socket.on('connect', function() {
   // Connected, let's sign-up for to receive messages for this room
   socket.emit('room', room);
});

socket.on('message', function(data) {
   console.log('Incoming message:', data);
});`


***



`server.js`
`// attach Socket.io to our HTTP server
io = socketio.listen(server);

// handle incoming connections from clients
io.sockets.on('connection', function(socket) {
    // once a client has connected, we expect to get a ping from them saying what room they want to join
    socket.on('room', function(room) {
        socket.join(room);
    });
});

// now, it's easy to send a message to just the clients in a given room
room = "abc123";
io.sockets.in(room).emit('message', 'what is going on, party people?');

// this message will NOT go to the client defined above
io.sockets.in('foobar').emit('message', 'anyone in this room yet?');`