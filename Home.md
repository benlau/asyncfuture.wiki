Welcome to the asyncfuture wiki!

Roadmap
======

v0.4 Release
============

New API
--------

1. Deferred::track()

2. Deferred::complete(QList)

Bug Fixed
---------

 1. subscribe() does not able to use in non-main thread.

Changes
-------
1. subscribe() - Run callback on main thread in any case.
1. subscribe() - Able to handle a callback with return type of QFuture
1. context() - Supported to use across thread
