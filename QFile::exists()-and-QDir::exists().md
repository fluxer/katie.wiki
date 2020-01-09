This was done in https://github.com/fluxer/katie/commit/e1b4131846f1c94d42daae524341765b5aa68fea. The methods no longer retrun `true` for paths that are not file or directory path respectively. Note that the behaviour for symbolic links has not changed, that is the methods will return `true` no matter if it resolves to file or directory.

No source compatible methods are in place because you should evaluate how to handle this in your projects and you can always cast the data yourself. For an example:
```
if (QFile::exists("/home/joe/mydir")) {
...
}
```

Should be changed to:
```
if (QDir("/home/joe/mydir").exists()) {
...
}