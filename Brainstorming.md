Here are a few ideas:

- use Freetype2 rasterizer and remove QRasterizer
- reimplement classes with [STL alternatives](https://github.com/fluxer/katie/tree/recontainers)
  - QVarLenghtArray with std::array
  - QMap with std::map
  - QReadLocker/QReadWriteLock with std::shared_lock/std::shared_mutex
  - QWriteLocker/QReadWriteLock with std::unique_lock/std::shared_mutex
  - QTextStream/QDatastream with std::stringstream
  - etc.
- use [libvips](https://github.com/libvips/libvips) or [imlib2](https://sourceforge.net/projects/enlightenment/) for image operations
- `Q_NO_RESERVE` compile time definition to disable reserving space for elements in containers, e.g. `QHash`, for memory constrained systems
- tune `QFile` I/O with `posix_fadvise`
- optionally [lock](https://github.com/fluxer/katie/commit/a3bf2c4370e5745a691122f32211de64c081e6c1) `QFile` I/O with `flock`
- optionally encrypt `QTemporaryFile` content
- write script to shuffle struct members and find most optimal order to reduce the struct size