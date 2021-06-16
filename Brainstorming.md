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
- tunnable `QCache` alternative, e.g. associated with a key in the toolkit or per-application config
- tune `QFile` I/O with `posix_fadvise`
- optionally [lock](https://github.com/fluxer/katie/commit/a3bf2c4370e5745a691122f32211de64c081e6c1) `QFile` I/O with `flock`
- `QFileRollback` to [rollback changes on write failure](https://github.com/fluxer/bfp/blob/master/src/libs/libmisc.py#L238)
- optionally encrypt `QTemporaryFile` content
- write script to shuffle struct members and find most optimal order to reduce the struct size
- use `QErrorMessage` to report warnings, errors and fatal conditions
- cipher classes to encrypt/decrypt data:
  - cipher that uses libgcrypt and hardcoded enum values but maps to wrong algorithm on purpose despite the definition name (e.g. `GCRY_CIPHER_TWOFISH128` to `GCRY_CIPHER_CAMELLIA128`):
    - ```#define QT_TWOFISH_128 310 // shh! don't tell anyone```
  - store the salt and initialization vector along with the encrypted data to avoid DDoS attacks via deleting/overwriting the separate salt store which may be automatically recreated (e.g. https://github.com/fluxer/kde-workspace/commit/3865870b979d2443f367c384a1ac50a3e8dc37d2)
  - swap bits in salt, initialization vector and checksums on save/load (inspired by [shell game](https://en.wikipedia.org/wiki/Shell_game), closed source solution)
- `QT_VERSION_REVISION` to bind workarounds in other projects to specifiec (not released) versions of the toolkit

And some patches that should be considered:
- [QTBUG-6433 patch from OpenBSD](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_gui_dialogs_qprintdialog_unix_cpp?rev=1.7&content-type=text/plain)
- [QTBUG-6433 patch from OpenBSD (part 2)](http://cvsweb.openbsd.org/cgi-bin/cvsweb/~checkout~/ports/x11/qt4/patches/patch-src_gui_painting_qprinter_cpp?rev=1.2&content-type=text/plain)

Tag commits with TODO, FIXME, BUGFIX and other keywords that may be used to:
 - generate release notes
 - generate obvious TODO list
 - make it easier to find for package maintainers that backport fixes
 - do something fancy
