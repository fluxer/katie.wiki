:warning: **This page is work in progress** :warning:

## Things done the CMake way
- `WITH_<PACKAGE>`
- `ENABLE_TESTING`

## Things not done the CMake way
- `KATIE_PLATFORM` - because CMake does not get it right all the times in which case `if(UNIX)` and `if(CMAKE_SYSTEM_NAME MATCHES "Linux")` may return different results, or `if(UNIX)` returning `TRUE` but the host OS is native Windows (not a silver bullet, it affects only Katie after all)
- `KATIE_TYPE` - because `SHARED` and `STATIC` builds cannot be performed from the same build tree (obsoleted by `BUILD_SHARED_LIBS`? there was a variable for static libraries too)
- `KATIE_ARCHITECTURE` - because x86_64 and amd64 differences between platforms
- `KATIE_COMPILER` - because `AppleClang` and other pretenders
- `QT_PREFIX_PATH`, `QT_HEADERS_PATH`, `QT_LIBRARIES_PATH`, etc. - because GNUInstallDirs is simply not enough

## Custom CMake modules
- All of our CMake modules support `<PACKAGE>DIR` environmental variable which if pointing to a directory with `include/<package_header>.<suffix>` and `lib/<package_library>.<suffix>` will be used instead of what CMake can find by default. This should rarely find use case since we provide toolchain files but it may be useful when building ala [Linux From Scratch two-pass builds](http://www.linuxfromscratch.org/lfs/view/development/chapter05/gcc-pass1.html) - packages can be anywhere like in [GoboLinux](http://www.gobolinux.org/), [Bedrock](http://bedrocklinux.org/), etc. Or at least in theory. This should avoid the need to learn and remember about CMake module variables and overriding them via `-DSQLITE_LIBRARIRIES="-L/home/joe/mysqlite -lmysqlite"` and the like.

## Compatibility with CMake's Qt4 module :8ball: 
- `KATIE_COMPAT` - imported targets, `QT_<COMPONENT>_INCLUDES`, `QT4_<COMPONENT>_LIBRARY`, etc. compat but macros from Qt4 modules are still used. components definitions (e.g. `QT_CORE_DEFINITIONS`) are yet to be decided how should be handled but if your build system makes use of `QT_DEFINITIONS` all should be well since it includes feature definitions.
- adding `find_package(Katie)` before `find_package(Qt4)` with `if(NOT Katie_FOUND)` guard is simple
- [porting](https://github.com/fluxer/grantlee) [to](https://github.com/fluxer/qarma) [Katie](https://github.com/fluxer/qimageblitz) [is](https://github.com/fluxer/qca) [not](https://github.com/fluxer/poppler) [that](https://github.com/fluxer/modemmanager-qt) [hard](https://github.com/fluxer/networkmanager-qt) [tough](https://github.com/fluxer/libechonest)

## Quirks and oddities
- SQlite is not really optional* and bundled, the SQL component is useless without at least one driver
- libpng is not really optional* and bundled, the images the toolkit uses are in that format
- ZLib is not optional, miniz is bundled and used when ZLib cannot be found because the Network component (among other things) requires compression support
- `KATIE_BOOTSTRAP` is used to build native tools when cross-compiling (e.g. via MinGW on UNIX)
- `KATIE_ALLINONE` is experimental option to help us deal with namespace collisions and gruesome practices while decreasing the build time at the expense of more system resources required for short period of time which in more cases is beneficial
- use of potentional bad `CMAKE_INCLUDE_DIRECTORIES_BEFORE` to guarantee proper build even if Qt4/Katie is installed on the system and headers from the system path do not take precedence over local headers

Unless `WITH_<PACKAGE>=FALSE` is used, in which case even the bundled copies are not used and the features that require the package will be disabled

## Things CMake does not get right :bug: 
- `enable_language(ASM`) and MSVC (tested with 2013) is borked, `enable_language(ASM-ATT)`/`enable_language(ASM_MASM)` do not work either because they either require different file extensions or the tools required are not detected at all
- LLVM detected as MSVC on Windows (natively), or at least it looks that way because CMake tries to use MSVC style arguments
- after list is being used once in `foreach()` it is mutated into string which breaks the Qt4 module compat mode in 3.4+ and a sequentual `foreach()` does not loop the same way the first `foreach()` did over the entries in the list
- the NSIS/ZIP/whatelse package generators do not support `CPACK_SET_DESTDIR` (and CMake devs do not care)
- lack of per-target build flags for specific language (e.g. `CXX_COMPILE_FLAGS` and `C_COMPILE_FLAGS`, `COMPILE_OPTIONS` is just as bogus as the deprecated `COMPILE_FLAGS`) as properties, that means that applying flags with mixed (e.g. C and C++) sources can cause compiler errors