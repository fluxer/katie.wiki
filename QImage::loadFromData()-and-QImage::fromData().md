This was done in https://github.com/fluxer/katie/commit/81c6f05fe41d69431240bb14037da77bd0b76dce, the methods actually need the data to be `char*` not `uchar*` and this avoids `reinterpret_cast` which should reduce compilation times.

No source compatible methods are in place because you should evaluate how to handle this in your projects and you can always cast the data yourself. For an example:

```
uchar* mydata;
...
QImage myimage;
myimage.loadFromData(mydata, strlen(mydata), "PNG")
...
```

Should be changed to:
```
uchar* mydata;
...
QImage myimage;
myimage.loadFromData(reiterpret_cast<const char*>(mydata), strlen(mydata), "PNG")
...
```

Or even better, with Qt4 compatibility:
```
uchar* mydata;
...
QImage myimage;
#ifndef QT_KATIE
myimage.loadFromData(mydata, strlen(mydata), "PNG")
#else
myimage.loadFromData(reiterpret_cast<char*>(mydata), strlen(mydata), "PNG")
#endif
...
```