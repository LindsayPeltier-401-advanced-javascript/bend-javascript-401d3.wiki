> Much of the Node.js core API is built around an idiomatic asynchronous event-driven architecture in which certain kinds of objects (called "emitters") emit named events that cause Function objects ("listeners") to be called.[Source](https://nodejs.org/api/events.html)

***

The following example shows a simple EventEmitter instance with a single listener. 

`const EventEmitter = require('events');`

`class MyEmitter extends EventEmitter {}`

`const myEmitter = new MyEmitter();`
`myEmitter.on('event', () => {`
  `console.log('an event occurred!');`
`});`
`myEmitter.emit('event');`

The eventEmitter.on() method is used to register listeners, while the eventEmitter.emit() method is used to trigger the event.

***
Javascript is event driven, and we can harness the power of events within the asynchronous environment to carefully choreograph our middleware functions. 