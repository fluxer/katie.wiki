:warning: **This page is work in progress** :warning:

## Things done the CMake way
- WITH_\<PACKAGE\>
- ENABLE_TESTING

## Things not done the CMake way
- KATIE_PLATFORM
- KATIE_TYPE
- KATIE_ARCHITECTURE
- KATIE_COMPILER
- QT_PREFIX_PATH, QT_HEADERS_PATH, QT_LIBRARIES_PATH, etc

## Custom CMake modules
- $ENV{\<PACKAGE\>DIR}

## Compatibility with CMake's Qt4 module
- KATIE_COMPAT
- find_package(Qt4) and if(NOT Katie_FOUND) (or KATIE_FOUND)

## Quirks and oddities
- SQlite is not optional
- KATIE_BOOTSTRAP is used to build native tools when cross-compiling (e.g. via MinGW on UNIX)