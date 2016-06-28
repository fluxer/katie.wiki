## Building
- CMake does not detect LLVM properly on Windows
- If size matters build with MinSizeRel, LTO and no exceptions
- Create packages via `cpack` or `make package`
- Watch for tools/scripts that alter environmental variables (e.g. sudo) such as `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`
- ...

## Installing
- On Windows create NSIS package and use it
- ...

## Using
- ...