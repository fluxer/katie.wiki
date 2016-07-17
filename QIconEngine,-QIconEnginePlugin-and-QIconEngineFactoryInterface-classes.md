

This was done in https://github.com/fluxer/katie/commit/c7c7f41c2bb06e20442efce438daec22a19869ce, the virtual hooks are not more too which does not follow what is currently in Qt5. Do note that the _com.trolltech.Qt.QIconEngineFactoryInterfaceV2_ interface is no more.

While there are typedefs any class in your own projects that inherits a class that has been merged will have to inherit the non-versioned veersion now. For an example:

```
class MyIconEngine: public QIconEngineV2
{
...
}
```

Should be changed to:

```
class MyIconEngine: public QIconEngineV2
{
...
}
```

Or even better, with Qt4 compatibility:

```
#ifndef QT_KATIE
class MyIconEngine: public QIconEngineV2
#else
class MyIconEngine: public QIconEngine
#endif
{
...
}
```