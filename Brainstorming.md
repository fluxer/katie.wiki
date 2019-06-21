Here are a few ideas:

- use Freetype2 rasterizer and remove QRasterizer
- replace use of custom with STL containers, starting with internals
  - QVarLenghtArray with std::array
  - QMap with std::map
  - etc.
- replace use of zlib with zstd wrapper, for testing purposes there is [zstd branch](https://github.com/fluxer/katie/tree/zstd)
- replace use of pthread with STL alternatives, for testing purposes there is [nopthread branch](https://github.com/fluxer/katie/tree/nopthread)
  - QWaitCondition with std::conditional_variable
  - QReadLocker/QReadWriteLock with std::shared_lock/std::shared_mutex
  - QWriteLocker/QReadWriteLock with std::unique_lock/std::shared_mutex
  - etc.
- use libvips for image operations
- use libutf8proc for UTF encoding, decoding, etc.