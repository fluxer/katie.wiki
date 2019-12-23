This was done in https://github.com/fluxer/katie/commit/67c97865c00feaf8e354abd692fc2d0622495673. Groups and arrays are handled just as any other value type. In addition, the default (native) format is JSON not INI. The INI format does not support UTF-encoded and escaped characters for now either.

No source compatible methods are in place because you should evaluate how to handle this in your projects. For an example:
```
settings.beginGroup("a");
settings.setValue("b", 1);
settings.endGroup()
```

Should be changed to:
```
settings.setValue("a/b", 1);
``