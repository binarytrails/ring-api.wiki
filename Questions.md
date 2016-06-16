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

## RESTful HTTP server

### Callback to Javascript from RESTful API

@TODO

### REST vs WebSockets

@TODO

### Technology choice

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

