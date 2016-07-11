## Building
- Make use of the [toolchain](https://github.com/fluxer/katie/blob/master/cmake/archlinux-mingw.cmake) [files](https://github.com/fluxer/katie/blob/master/cmake/win32-mingw.cmake)
- KATIE_TYPE, KATIE_ARCHITECTURE, KATIE_COMPILER, etc. should help you cross-compile
- QT_PREFIX_PATH, QT_HEADERS_PATH, QT_LIBRARIES_PATH, etc. should help you package the way you see fit
- CMake does not detect LLVM properly on Windows
- If size matters build with MinSizeRel, LTO and no exceptions
- Create packages via `cpack` or `make package`
- ...

## Installing
- On Windows create NSIS package and use it
- ...

## Using
- Watch for tools/scripts that alter environmental variables (e.g. sudo) such as `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`
- ...