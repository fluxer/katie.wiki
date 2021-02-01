Here are a few ideas:

- use Freetype2 rasterizer and remove QRasterizer
- reimplement classes with [STL alternatives](https://github.com/fluxer/katie/tree/recontainers)
  - QVarLenghtArray with std::array
  - QMap with std::map
  - QReadLocker/QReadWriteLock with std::shared_lock/std::shared_mutex
  - QWriteLocker/QReadWriteLock with std::unique_lock/std::shared_mutex
  - QTextStream/QDatastream with std::stringstream
  - etc.
- use [libvips](https://github.com/libvips/libvips) for image operations
- `Q_NO_RESERVE` compile time definition to disable reserving space for elements in containers, e.g. `QHash`, for memory constrained systems
- tune `QFile` I/O with `posix_fadvise`
- optionally [lock](https://github.com/fluxer/katie/commit/a3bf2c4370e5745a691122f32211de64c081e6c1) `QFile` I/O with `flock`
- optionally encrypt `QTemporaryFile` content
- write script to shuffle struct members and find most optimal order to reduce the struct size

And some patches that should be considered:
- [QTBUG-6433 patch from OpenBSD](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_gui_dialogs_qprintdialog_unix_cpp?rev=1.7&content-type=text/plain)
- [QTBUG-6433 patch from OpenBSD (part 2)](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_gui_painting_qprinter_cpp?rev=1.2&content-type=text/plain)
- [open files limits patch from OpenBSD](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_network_socket_qnativesocketengine_unix_cpp?rev=1.2&content-type=text/plain)
- [GIF image handler crash fix patch from OpenBSD](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/Attic/patch-src_gui_image_qgifhandler_cpp?rev=1.1&content-type=text/plain)
- [XML parser patch from OpenBSD](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/Attic/patch-src_xml_sax_qxml_cpp?rev=1.1.4.1&content-type=text/plain)