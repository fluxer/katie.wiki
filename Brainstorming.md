Here are a few ideas:

- use Freetype2 rasterizer and remove QRasterizer
- reimplement classes with STL alternatives
  - QVarLenghtArray with std::array
  - QMap with std::map
  - QReadLocker/QReadWriteLock with std::shared_lock/std::shared_mutex
  - QWriteLocker/QReadWriteLock with std::unique_lock/std::shared_mutex
  - QTextStream/QDatastream with std::stringstream
  - etc.
- use [libvips](https://github.com/libvips/libvips) for image operations
- `Q_NO_RESERVE` compile time definition to disable reserving space for elements in containers, e.g. `QHash`, for memory constrained systems
- using JSON as [native settings](https://github.com/fluxer/katie/commit/0478de5df9d16f4495a3d77c9803790f9413d780) format (`QSettings::NativeFormat`)
- tune `QFile` I/O with `posix_fadvise`