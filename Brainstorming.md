Here are a few ideas:

- use Freetype2 rasterizer and remove `QRasterizer`
- reimplement classes with [STL alternatives](https://github.com/fluxer/katie/tree/recontainers)
  - `QVarLenghtArray` with `std::array`
  - `QMap` with `std::map`
  - `QReadLocker`/`QReadWriteLock` with `std::shared_lock`/`std::shared_mutex`
  - `QWriteLocker`/`QReadWriteLock` with `std::unique_lock`/`std::shared_mutex`
  - `QTextStream`/`QDatastream` with `std::stringstream`
  - etc.
- use [libvips](https://github.com/libvips/libvips) for image operations
- `Q_NO_RESERVE` compile time definition to disable reserving space for elements in containers, e.g. `QHash`, for memory constrained systems
- tunnable `QCache` alternative, e.g. associated with a key in the toolkit or per-application config
- tune `QFile` I/O with `posix_fadvise`
- optionally [lock](https://github.com/fluxer/katie/commit/a3bf2c4370e5745a691122f32211de64c081e6c1) `QFile` I/O with `flock`
- `QFileRollback` to [rollback changes on write failure](https://github.com/fluxer/bfp/blob/master/src/libs/libmisc.py#L238)
- optionally encrypt `QTemporaryFile` content
- write script to shuffle struct members and find most optimal order to reduce the struct size
- use `QErrorMessage` to report warnings, errors and fatal conditions
- `QT_VERSION_REVISION` to bind workarounds in other projects to not released versions of the toolkit
- gdb-like tool for the GUI component, to be done on the [repaintengine](https://github.com/fluxer/katie/tree/repaintengine) branch via Cairo scripting feature
- tune quality of images saved via `QImageWriter` based on its width, height and the desktop resolution
- fuzz tool for applications
  - set random writable `QObject`/`QWidget` property to random value
  - process events
  - trigger random public signal
  - process events
  - repeat

And some patches that should be considered:
- [QTBUG-6433 patch from OpenBSD](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_gui_dialogs_qprintdialog_unix_cpp?rev=1.7&content-type=text/plain)
- [QTBUG-6433 patch from OpenBSD (part 2)](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_gui_painting_qprinter_cpp?rev=1.2&content-type=text/plain)

Tag commits with TODO, FIXME, BUGFIX and other keywords that may be used to:
 - generate release notes
 - generate obvious TODO list
 - make it easier to find for package maintainers that backport fixes
 - do something fancy
