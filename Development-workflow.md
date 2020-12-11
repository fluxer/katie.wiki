_Some of the practises noted bellow are subject to change!_

## Git repository
Force pushing is not uncommon, you have been warned. This is done to make future bisecting and bug triaging less frustrating. As the project matures, that will not be done as often as it is done now and most of the refactoring will be done on separate branches.

## Static data
In many cases using immutable static data rather than generating at runtime and caching it is more optimal. For that reason there are a lot of data tables that have to be maintained and the data has to be converted to types usable in C++ thus there are many [scripts](https://github.com/fluxer/katie/tree/master/scripts) to deal with that.

Most of the tables have been refactored and follow naming such as `MIBTbl` which makes it easy to look for however that is still work in progress. There are also tables which data is filled, reviewed and updated as needed by maintainers due to often changes in the source of data and its format.

## Testing
Tests are being imported and adjusted as needed from stock [Qt4 copy](https://github.com/fluxer/qt). Tests for important changes done so far are either already in place or have been omitted because they require complete rewrite before making it into the source tree.

## Releases
Neither source nor binary compatibility is guratneed between releases. The project strives to keep things tide and that will not change. If there is a breaking change, the changes that need to be applied to other projects is kept to minimum with backwards compatiblity where possible and usually noted at the [main wiki page](https://github.com/fluxer/katie/wiki).

Release [notes](https://github.com/fluxer/katie/releases/tag/4.9.0-rc17) list any important changes, individuals can also [compare](https://github.com/fluxer/katie/compare/4.9.0-rc16...4.9.0-rc17) releases if they want to.

New release, or release candidate (RC), is not made until all known regressions have been fixed and new features have been deemed stable, not in timely manner (weekly, monthly, etc.). If you encounter an issue while testing the latest version try to reproduce it with earlier versions and [let us know](https://github.com/fluxer/katie/issues) about it.

## Operating System and architecture specifiec
The project is build on all supported Operating Systems, except Solaris (OpenIndiana) which has known issue, aswell as atleast one cross-build is performed prior to release.

All standard requirements besides C++11 compatible runtime and compiler are checked for if they are newer than [POSIX.1c](https://en.wikipedia.org/wiki/POSIX) are checked for (or should be) and are optional. There is little architecture specifiec code and it is mostly in JavaScriptCore which is the engine used by the KtScript component.