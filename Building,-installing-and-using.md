:warning: **This page is work in progress** :warning:

## Building
- Make use of the [toolchain](https://github.com/fluxer/katie/blob/master/cmake/archlinux-mingw.cmake) [files](https://github.com/fluxer/katie/blob/master/cmake/win32-mingw.cmake)
- Learn how to take advantage of the [flexible](The-build-system) [build system](https://cmake.org/cmake/help/v3.5/)
- If size matters build with `MinSizeRel` as `CMAKE_BUILD_TYPE`, LTO and no exceptions
- If time and disk space for building matters build with `KATIE_ALLINONE` set to `ON`
- Create packages via `cpack` or `make package`
- ...

## Installing
- On Windows create NSIS package and use it
- ...

## Using
- Watch out for tools/scripts that alter environmental variables (e.g. sudo) such as `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`
- On Windows `Katie_DIR` must point to the cmake subdirectory of the Katie installation path (e.g. `C:\Program Files\Katie\cmake`) otherwise it will not be found by applications that use CMake and want to build against Katie
- ...