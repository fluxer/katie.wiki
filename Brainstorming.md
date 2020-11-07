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
- optionally [lock](https://github.com/fluxer/katie/commit/7eaf6f2a37755fa57d47cc52f0143792017db1cf) `QFile` I/O with `flock` or use `O_SYNC` flag when unbuffered
- optionally encrypt `QTemporaryFile` content
- write script to shuffle struct members and find most optimal order to reduce the struct size