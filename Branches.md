**Changes on any branch should be considered experimental, i.e. bare minimum time has been invested to explore the possibility of new feature while retaining compatibility as much as possible with preparation for the change being done to [Katana Desktop Environment](http://fluxer.github.io/katana/) ahead when required. These branches may or may not be merged into master.**

# repaintengine
The raster paint engine is rewritten on that branch. Before it is merged support for `QImage::Format_Indexed8` will most likely be dropped, painting on such format was never supported.

# newtests
Mostly compatibility tests that have to be adjusted. For example `qstrcmp()` and the like behave exactly the same as they do for plain `char` arrays for consistency thus `QByteArray` and `QString` tests fail.

# reeventdispatcher
The event dispatching is rewritten on that branch. It turned that it may not be worth to use `poll()` for that since iterating over the result (for multiple file-descriptors) will have to be done anyway to check for errors and `pollfd` structs have to outlive the poll basically leading to reinventing `fd_set`.

# recontainers
Optimization based on new `QVector<T>`/`QList<T>` implementation is on that branch. Yields minor performance increase.

# resigpipe
`SIGPIPE` signal handler is restored where appropriate. Regresses performance (especially on any BSD) and signal handlers are documented as unsafe to deal with.

# rexpm
The XPM format handler is rewritten on that branch. Potential to support read all XPM version (1, 2 and 3) but with limit on colors count for writing right now.

# reregion
The `QRegion` class is rewritten on that branch. Defunct.

# qfilelock
Locking files opened via `QSettings` is done on that branch. Mandatory locking is as bad as it can be and turned out to cause more problems than it solved when it was tested.

# noqrasterizer
Dropped the non-antialized rasterizer on that branch. Issues in the antialiasing code paths where discovered while testing it.

# constornotconst
Demonstration of what I consider to be either bug in compilers or a flaw in the C++ standard if not both. Either way `const` itself can be re-defined to anything - the damage a header doing so can do.
