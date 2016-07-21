:warning: **This page is work in progress** :warning:

## Building
- Make use of the [toolchain](https://github.com/fluxer/katie/blob/master/cmake/archlinux-mingw.cmake) [files](https://github.com/fluxer/katie/blob/master/cmake/win32-mingw.cmake)
- Learn how to take advantage of the [flexible](The-build-system) [build system](https://cmake.org/cmake/help/v3.5/)
- CMake does not detect LLVM properly on Windows
- If size matters build with MinSizeRel, LTO and no exceptions
- Create packages via `cpack` or `make package`
- ...

## Installing
- On Windows create NSIS package and use it
- ...

## Using
- Watch out for tools/scripts that alter environmental variables (e.g. sudo) such as `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`
- ...