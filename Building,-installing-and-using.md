:warning: **This page is work in progress** :warning:

## Requirements
The following software is required to build the project:
- Git client
- CMake
- A C++ compiler, GCC and CLang are the only compilers supported right now
- Platform dependent threads implementation
- [zlib](http://zlib.net)
- [OpenSSL](http://openssl.org)

The following software is recommended to build the project:
- [Python](https://www.python.org/)
- Standard C library specific Network Information Service (NIS) implementation
- [libpng](http://www.libpng.org/pub/png/libpng.html)
- ...

## Building
- Learn how to take advantage of the [flexible](The-build-system) [build system](https://cmake.org/)
- If size matters build with `MinSizeRel` as `CMAKE_BUILD_TYPE`, LTO and no exceptions
- If time and disk space for building matters build with `KATIE_ALLINONE` set to `ON`
- Create packages via `cpack`, `make package` or a native package via the provided package files for various [distributions](https://en.wikipedia.org/wiki/Linux_distribution)
  - Building and installing on [Debian](https://www.debian.org/)
  - Building and installing on [Arch Linux](https://www.archlinux.org/)
  - Building and installing on other [UNIX](https://en.wikipedia.org/wiki/Unix)-like system

## Instructions
### Debian
### Arch Linux
### Other

## Using
- Watch out for tools/scripts that alter environmental variables (e.g. sudo) such as `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`
- On Windows `Katie_DIR` must point to the cmake subdirectory of the Katie installation path (e.g. `C:\Program Files\Katie\cmake`) otherwise it will not be found by applications that use CMake and want to build against Katie
- ...
