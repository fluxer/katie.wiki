Here are a few ideas:

- replace custom anti-aliased rasterizer ([qgrayraster.c](https://github.com/fluxer/katie/blob/master/src/gui/painting/qgrayraster.c)) with Freetype2 rasterizer calls *or* improve QRasterizer
- replace use of custom with STL containers, starting with internals
  - QVarLenghtArray with std::array
  - QMap with std::map
  - etc.
- replace use of zlib with zstd wrapper, for testing purposes there is [zstd branch](https://github.com/fluxer/katie/tree/zstd)
- replace use of pthread with STL alternatives, starting with internals
  - QWaitCondition with std::conditional_variable
  - QReadLocker/QReadWriteLock with std::shared_lock/std::shared_mutex
  - QWriteLocker/QReadWriteLock with std::unique_lock/std::shared_mutex
  - etc.
- use libvips for image operations
- use libutf8proc for UTF encoding, decoding, etc.