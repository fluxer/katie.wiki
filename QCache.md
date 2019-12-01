`QCache` maximum cost meaning has changed with https://github.com/fluxer/katie/commit/c8e884c2d3a4dbd95973d639cf2265733e1ee24b.

Besides limit for item cost during inseration, maximum cost also means number of elements the cache will hold before discarding the first element in the cache. `QCache` will reserve space for the specified maximum cost which means you can experience high memory usage if you the cost is not a small number. For an example:

```
mycache->setMaxCost(reallybignumber * 1024);
```

Should be changed to:
```
int reasonable = qMax(reallybignumber / 4, 100)
mycache->setMaxCost(reasonable);
```

Or even better, with Qt4 compatibility:
```
#ifndef QT_KATIE
mycache->setMaxCost(reallybignumber * 1024);
#else
int reasonable = qMax(reallybignumber / 4, 100)
mycache->setMaxCost(reasonable);
#endif
```