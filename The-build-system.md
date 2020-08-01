## Build features
There are many compile time [options](https://raw.githubusercontent.com/fluxer/katie/master/src/core/global/qconfig.h.cmake) you can choose to opt-out from, simply pass the respective option as CMake defined variable, e.g. `cmake . -DQT_NO_<OPTION>=1`. Do note that if requirements are not met for the options they may be automatically turned off.

## Things done the CMake way
- `WITH_<PACKAGE>` - all optional dependencies can be enabled or disabled
- `CMAKE_POSITION_INDEPENDENT_CODE` - affects the project itself and other projects

## Things not done the CMake way
- `KATIE_PLATFORM` - because CMake does not get it right all the times in which case `if(UNIX)` and `if(CMAKE_SYSTEM_NAME MATCHES "Linux")` may return different results when it should not, or `if(UNIX)` returning `TRUE` but the host OS is native Windows. Not a silver bullet, it affects only Katie after all
- `KATIE_TYPE` - because `SHARED` and `STATIC` builds cannot be performed from the same build directory (`CMAKE_BINARY_DIR`). It is similar to [BUILD_SHARED_LIBS](https://cmake.org/cmake/help/latest/variable/BUILD_SHARED_LIBS.html) which is not mandatory
- `KATIE_ARCHITECTURE` - because x86_64 and amd64 differences between platforms
- `KATIE_COMPILER` - because `AppleClang` and other pretenders
- `KATIE_PREFIX_<FULL|RELATIVE>`, `KATIE_HEADERS_<FULL|RELATIVE>`, `KATIE_LIBRARIES_<FULL|RELATIVE>`, etc. - because `GNUInstallDirs` is simply not enough, but a good base
- `KATIE_TESTS` - because automatic tests and benchmarks are build as tests
- `KATIE_BENCHRMARKS` - because automatic tests and benchmarks are build as tests
- script is used to run the tools during the build stage (`moc`, `uic`, `rcc` and `lrelease`) instead fo relying on CMake to handle `RPATH` properly and the host system to support it
- `KATIE_CROSS_EXEC` - required for cross-compiling, it should be set to [QEMU](https://www.qemu.org/) executable that will be used to run the tools during the build stage (`moc`, `uic`, `rcc` and `lrelease`)
- `KATIE_SHELL` - used as [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)) for Shell scripts (`profile-<arch>.sh`, `exec.sh` and `dbg.sh`)

## Custom CMake modules
- All of our CMake modules support `<PACKAGE>DIR` environmental variable which if pointing to a directory with `include/<package_header>.<suffix>` and `lib/<package_library>.<suffix>` will be used instead of what CMake can find by default. This should rarely find use case but it may be useful when building ala [Linux From Scratch two-pass builds](http://www.linuxfromscratch.org/lfs/view/development/chapter05/gcc-pass1.html) - packages can be anywhere like in [GoboLinux](http://www.gobolinux.org/), [Bedrock](http://bedrocklinux.org/), etc. Or at least in theory. This should avoid the need to learn and remember about CMake module variables and overriding them via `-DSQLITE_LIBRARIRIES="-L/home/joe/mysqlite -lmysqlite"` and the like.

## Compatibility with CMake's Qt4 module :8ball: 
- `KATIE_COMPAT` - imported targets, `QT_<COMPONENT>_INCLUDES`, `QT4_<COMPONENT>_LIBRARY`, `QT4_<COMPONENT>_DEFINITIONS`, etc. compat but macros from Qt4 modules are still used. If your build system makes use of `QT_DEFINITIONS` (for CMake) or `Cflags` (for Autotools, via pkg-config) all should be well since it includes feature definitions.
- porting [to](https://github.com/fluxer/qarma) Katie [is](https://github.com/fluxer/poppler) not [that](https://github.com/fluxer/qimageblitz) hard [tough](https://github.com/fluxer/qca), you may fix some issues in the process too

## Quirks and oddities
- SQlite is not really optional, the SQL component is useless without atleast one driver and the driver is used in many projects
- libpng is not really optional, the toolkit uses images in PNG format and `QImage` streaming via `QDataStream` uses PNG format by default
- `KATIE_ALLINONE` is option to help us deal with namespace collisions and gruesome practices while decreasing the build time at the expense of more system resources required for short period of time which in most cases is beneficial, in terms of optimizations the effect is pretty much the same as [Link Time Optimization (LTO)](https://www.llvm.org/docs/LinkTimeOptimization.html). This technique is also known as [unity build](http://onqtam.com/programming/2018-07-07-unity-builds/). We also support CMake version as old as 2.8.12.2 which means even with the existence of [CMAKE_UNITY_BUILD](https://cmake.org/cmake/help/latest/prop_tgt/UNITY_BUILD.html) option we do not have to depend on bleeding edge version when the cost is only a few lines of code
- `KATIE_UTILS` is option to build utilities required for maintaining the toolkit
- `KATIE_TOOLS_SUFFIX` is option to suffix the tools avoiding possible conflicts with other toolkits
- use of potential bad `CMAKE_INCLUDE_DIRECTORIES_BEFORE` along with strict `include_directories()`  as a temporary solution to guarantee proper build even if Qt4/Katie is installed on the system and headers from the system path do not take precedence over local headers due to many uses of system header-style inclusion in the source code (e.g. `#include <qfoo.h>` instead of `#include "qfoo.h"`)
- all files that the project provides once installed can be installed separately or as part of component, that includes `Runtime`, `Tools`, `Devel` and `Doc`. Each component has respective installation target, e.g `install-runtime` for the `Runtime` component

## Things CMake does not get right :bug: 
- after list is being iterated over once in `foreach()` it is mutated into string which breaks the Qt4 module compat mode in 3.4.x and some 3.5.x releases, a sequentual `foreach()` does not loop the same way the first `foreach()` did over the entries in the list
- `CMAKE_<LANG>_STANDARD` has no effect on `try_compile()`
- due to `CMAKE_VISIBILITY_INLINES_HIDDEN` in 2.8.12.x and maybe even newer releases `-fvisibility-inlines-hidden` may be passed to the C compiler which is not valid, some compilers reject it and fail but GCC is known to issue a warning and continue
- `check_symbol_exists()` cannot detect functions marked as external via `extern` keyword
- `MinSizeRel` type build with [LLVM linker](https://lld.llvm.org/) (which is becoming default on FreeBSD) is not supported even in current versions