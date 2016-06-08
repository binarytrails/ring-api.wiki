# Design

There are two ways to interact with the Ring-daemon. In both cases, you are using the client. You can either run a **Client script** located at the project root called *client.py* that instantiates the Client class located in *ring_api/client.py* or import the *ring_api/client.py* in **Real-time** in a Python interpreter.

## API

It has a modular layout which means that the Cython API is independent of the RESTful API.

    ring_api/
        ├── client.py
        ├── interfaces
        │   ├── configuration_manager.pxd
        │   └── dring.pxd
        │
        ├── restfulserver
        │   ├── api
        │   │   ├── ring.py
        │   │   ├── root.py
        │   │   └── user.py
        │   └── server.py
        │
        ├── setup.py
        ├── utils
        │   └── std.pxd
        │
        └── wrappers
            └── dring.pyx

### Cython API

First, we expose the Ring-daemon interfaces located in the */usr/include/dring/* header files. We accomplish that using Cython by rewritting the relevant parts we wish to expose. This *.pxd* files are located in the *interfaces/* directory. Afterwards, we wrap these interfaces using Cython again to sanitize between Cython <-> Python. These *.pyx* files are located in *wrappers/*.

By itself, Cython wrapping may be considered an API because it is iteracting with C++ Ring-daemon. In the Real-time mode, you're using the Cython wrappers without the need to start a RESTful API server.

### RESTful API

The API modules which are located in the *restfulserver/api/* are receiving an instance of the dring during intialization which is located in the Cython wrappers. The server uses directly this instance to communicate with the Ring-daemon.

#### Layout

This is a general layout that we should respect in all of the API modules located in */restfulserver/api/*. As the API will become bigger, we should keep it intuitive and consitent.

    /all_routes/, /<module>/routes/ -- returns available routes in JSON format.

    /, /<module>/                   -- returns an HTML formatted informative page.

    /<module>/<action>/<arg1>/...   -- returns actions performed by this modules.

## In-development Questions

It is the section where you write your uncertainties that you encountered. If you found an answer, it is good idea to write it here to share it with others.

### Threading: who controls who?

Location: ring_api/client.py : Client class : _start_main_loop().

There is a while loop that is used by the Ring daemon thread to poll_events(). The purpose of the poll_events() is to referesh the different events triggered by the daemon. For example, an incomming text message that would generate a certain event.

## Rewriting or Recycling D-Bus

It is a good idea to rewritting it to keep it as clean and logically consistent as possible. However, certain parts may stay in C++ for optimization purposes.

## Encoding / decoding

    * Cython API: Should the Unicode be decoded in the wrappers?

        Yes, to leverage the encoding / decoding steps in the API using it.

    * RESTful API: Only JSON encoding or mixed?

        I think an API should have json and html at display the available routes correctly but it can be anything.

## Callback to Javascript from RESTful API

@TODO

## REST vs WebSockets

@TODO

