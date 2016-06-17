# In-development

It is the section where you write any uncertainties that you've encountered. If you find an answer, it is good idea to write it here to share it with others.

## Threading: who controls who?

Location: ring_api/client.py : Client class : _start_main_loop().

There is a while loop that is used by the Ring daemon thread to poll_events(). The purpose of the poll_events() is to refresh the different events triggered by the daemon. For example, an incoming text message that would generate a certain event.

## Rewriting or Recycling D-Bus

It is a good idea to rewrite it to keep it as clean and logically consistent as possible. However, certain parts may stay in C++ for optimization and reducing complexity purposes.

## Serialization

* Cython API: Should the Unicode be serialized in the wrappers?

   Yes, to leverage the serialization steps in the API using it.

* RESTful API: Only JSON or mixed?

   I think an API should have json and html at display the available routes correctly but it can be anything.

## Server side

### Callback to Javascript from RESTful API

It works using WebSockets.

### REST vs WebSockets

> In REST, or REpresentational State Transfer, is another abstraction for creating API’s for applications in a standardized way. They are fundamentally similar in that they receive to Requests for information, and then Responding to the request.

> REST organizes these Requests in predictable ways, using HTTP operation types, or verbs, to contruct appropriate responses. Requests originate from the client, and the common HTTP verbs include GET, POST, PUT, DELETE but there are several others. They correspond to expected operations, retrieving data, submitting data, updating data, and deleting data.

> The limitation with HTTP was that it was a “pull” paradigm. The browser would request or pull information from servers, but the server couldn’t push data to the browser when it wanted to. This means that browsers would have to poll the server for new information by repeating requests every so many seconds or minutes to see if there was anything new.

> For more real time interaction, or real time transfer or streaming of data, HTTP and REST aren’t the best suited protocol and abstraction combination. This is where Sockets and WebSockets shine."

Source : [WebSockets vs REST: Understanding the Difference](https://www.pubnub.com/blog/2015-01-05-websockets-vs-rest-api-understanding-the-difference/)

> A WebSocket is a standard protocol for two-way data transfer between a client and server. The WebSockets protocol does not run over HTTP, instead it is a separate implementation on top of TCP.A WebSocket is a standard protocol for two-way data transfer between a client and server. The WebSockets protocol does not run over HTTP, instead it is a separate implementation on top of TCP.

Source: [WebSockets](https://www.fullstackpython.com/websockets.html)

This means that sockets will be used. The decision boils down to whether we should only use sockets or a combination of a REST (HTTP) server used by the web client to *pull* the data from the Ring-daemon with the sockets (TCP) to allow the Ring-daemon to *push* the data to the web client.

#### WebSockets vs Socket.IO

[Socket.IO](https://github.com/socketio/engine.io) contains WebSocket and adds the [fallback transports](https://github.com/socketio/engine.io/tree/master/lib/transports). The user can define them by passing *transports* option to the server constructor:

    transports (<Array> String): transports to allow connections to (['polling', 'websocket'])

The advantage of using the WebSockets is that they are directly integrated to HTML5. The counter part is that [they are not supported by everyone](http://caniuse.com/#feat=websockets).

To ensure flexibility and support for a wider range of software, it would be better to use Socket.IO that contains the WebSocket implementation.

#### REST + Sockets vs pure Sockets

@TODO

### Technology choice

**Update 1:** This depends on the previous *REST vs Sockets* section.

The goal is define a multi-threaded RESTful server supporting OOP (in class views).

First, look into asyncio and twisted to establish a Python <-> JavaScript
 communications using sockets. This will help to decide the next part.

Three ways to do it:

1. Pure Bottle as OOP (needs custom code to make decorators)

2. Standalone CherryPy or CherryPy + Bottle

By itself, CherryPy is not aware of the HTTP GET, POST etc. WSGI things.

> The easiest way to increase performance is to install a multi-threaded server library like paste or cherrypy and tell Bottle to use that instead of the single-threaded default server -- [bottlepy.org](http://bottlepy.org/docs/dev/deployment.html)

See restfulserver/cherrypy draft:

    1. You can host a foreign WSGI application with the CherryPy server
    2. A CherryPy application can be hosted by another WSGI server

3. Twisted

