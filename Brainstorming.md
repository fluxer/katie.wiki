Here are a few ideas:

- replace custom anti-aliased rasterizer ([qgrayraster.c](https://github.com/fluxer/katie/blob/master/src/gui/painting/qgrayraster.c)) with Freetype2 rasterizer calls *or* improve QRasterizer
- replace internal use of custom with STL containers
  - QVarLenghtArray with std::array
  - QMap with std::map
  - etc.
- replace zlib with zstd wrapper, for testing purposes there is [zstd branch](https://github.com/fluxer/katie/tree/zstd)