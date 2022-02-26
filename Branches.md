**Changes on any branch should be considered experimental, i.e. bare minimum time has been invested to explore the possibility of new feature while retaining compatibility as much as possible with preparation for the change being done to [Katana Desktop Environment](http://fluxer.github.io/katana/) ahead when required. These branches may or may not be merged into master.**

# retextengine
The text engine and layout classes are rewritten on that branch. No ETA.

# repaintengine
The raster paint engine is rewritten on that branch. Uses Cairo 2D graphics library for painting.

# repaintengine2
The raster paint engine is rewritten on that branch. Uses Blend2D for painting.

# newtests
Mostly compatibility tests that have to be adjusted. For example `qstrcmp()` and the like behave exactly the same as they do for plain `char` arrays for consistency thus `QByteArray` and `QString` tests fail.

# reeventdispatcher
The event dispatching is rewritten on that branch. It turned that it may not be worth to use `poll()` for that since iterating over the result (for multiple file-descriptors) will have to be done anyway to check for errors and `pollfd` structs have to outlive the poll basically leading to reinventing `fd_set`.

# recontainers
Optimization based on new `QVector<T>`/`QList<T>` implementation is on that branch. Yields minor performance increase mostly due to reference counting scaling badly with CPU cores.

# resigpipe
`SIGPIPE` signal handler is restored where appropriate. Regresses performance (especially on any BSD) and signal handlers are documented as unsafe to deal with.

# reregion
The `QRegion` class is rewritten on that branch. Defunct.

# qfilelock
Locking files opened via `QSettings` is done on that branch. Mandatory locking is as bad as it can be and turned out to cause more problems than it solved when it was tested.

# webp
WebP image format handler is implemented on that branch. While initial benchmark did not show much difference compared to the PNG handler WebP images may be used for style pixmaps and icons later on if further benchmark show promising results.

There is also a custom image format on that branch, it beats PNG and WebP in terms of speed by far. As far as size is concerned images in the custom format are smaller in most cases, transparent or otherwise.

# lite
Much smaller version of Katie is on that branch. Things like session management may be done differently, i.e. instead of using X11 session management interface it may be done via the [properties](https://github.com/fluxer/kdelibs/commit/9fde88228a24aa0e10bce47b6b49e001b0b652b0) [system](https://github.com/fluxer/kde-playground/commit/f859dff78a2d61ffc0fad30745322e37b96cd357). Classes like `QPixmap`, `QAtomicInt`, `QVector<T>` are going away, so is `FILE` stream support and the XML component.

# noqrasterizer
Dropped the non-antialized rasterizer on that branch. Issues in the antialiasing code paths where discovered while testing it.

# constornotconst
Demonstration of what I consider to be either bug in compilers or a flaw in the C++ standard if not both. Anyway `const` itself can be re-defined to anything - the damage a header doing so can do.
