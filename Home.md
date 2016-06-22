# Index

* [Research](https://github.com/sevaivanov/ring-for-the-web#Research)
* [REST API Standards](https://github.com/sevaivanov/ring-api/wiki/REST-API-Standards)
* [Questions](https://github.com/sevaivanov/ring-api/wiki/Questions)

# Contributing

The drafts are located in [ring-api/extra/wiki-drafts/](https://github.com/sevaivanov/ring-api/tree/master/ring_api/extra/wiki-drafts). Publish only the documentation approved by the team members.

# Introduction

The documentation is at its early stage.

We performed a [research](https://github.com/sevaivanov/ring-for-the-web/blob/master/README.md) of possible ways to integrate [Ring-for-the-web](https://github.com/sevaivanov/ring-for-the-web) which led us to this solution.

Traditionally [Ring-daemon](https://gerrit-ring.savoirfairelinux.com/#/admin/projects/ring-daemon) was implemented using D-Bus client for communication. However, it is not present on any platform other than Gnu / Linux. Thus, the daemon *dring* has to be statically compiled with the top layers using it. The purpose of Ring-cython is to externalize the Ring-daemon functionality to enable direct communication with its process.

**Why not integrate a C++ RESTful server?**

The eligible libraries are listed in the [ring-for-the-web](https://github.com/sevaivanov/ring-for-the-web/tree/master/Server/Cpp#libraries) repository. It turns out that there are not many possibilities. Nevertheless, Restbed seemed the most promising one, but would it still be on the long run? The disadvantage of using Cython is that it takes more time to rewrite the interfaces to wrap them with Python but once it is done, the maintenance is minimal and the adjustments are made very quickly. Cython was created 8 years ago (2007) and Python in 1991. They are therefore certainly more mature than our best choices of C++ frameworks. It makes it a lot less probable that everything would go south on the internals. Fast-development opens the door to a lot of possibilities. For instance, unit and integration tests could be implemented to test the core of the Ring project with complex User Stories in no time. Benchmarks using build-in Python timing libraries are also there. What about the flexibility? Implementing in a High-Level language wouldn't make changing a REST framework a whole new mission. It would also be possible to write custom APIs of all kinds for different requirements. Finally, Cython allows to externalize parts of code directly in C / C++ which provides strictly objectively the best of both worlds.
