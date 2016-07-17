This was done in https://github.com/fluxer/katie/commit/9c733a3181d561f585980113306c254382afea8b, the methods were only for compatibility and convenience.

All of the functionality is available trough different route without penalty in the terms of performance (there should be improvement in fact) since `QDropEvent::mimeData()` is marked inline and you should adjust your projects. For an example:

```
TODO
```

Should be changed to:

```
TODO
```

Or even better, with Qt4 compatibility:

```
TODO
```

