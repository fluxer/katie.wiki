Here are a few ideas:

- use Freetype2 rasterizer and remove QRasterizer
- reimplement classes with STL alternatives
  - QVarLenghtArray with std::array
  - QMap with std::map
  - QReadLocker/QReadWriteLock with std::shared_lock/std::shared_mutex
  - QWriteLocker/QReadWriteLock with std::unique_lock/std::shared_mutex
  - etc.
- use [libvips](https://github.com/libvips/libvips) for image operations
- use [libutf8proc](https://github.com/JuliaStrings/utf8proc) for UTF encoding, decoding, etc. for testing purposes there is [utf](https://github.com/fluxer/katie/tree/utf) branch