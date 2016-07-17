This was done in https://github.com/fluxer/katie/commit/9c733a3181d561f585980113306c254382afea8b, the QDropEvent methods were only for compatibility and convenience. QMimeSource on the other side is just redundant now.

All of the functionality is available trough different route without penalty in the terms of performance (there should be improvement in fact) since `QDropEvent::mimeData()` is marked inline and you should adjust your projects. For an example:

```
void MyWidget::dropEvent(QDropEvent *event)
{
    if (e->provides("application/x-my-uri")) {
         qDebug() << "Uh, oh..";
    }
}
```

Should be changed to:

```
void MyWidget::dropEvent(QDropEvent *event)
{
    if (e->mimeData()->hasFormat(QLatin1String("application/x-my-uri"))) {
         qDebug() << "Uh, oh..";
    }
}
```

Or even better, with Qt4 compatibility:

```
void MyWidget::dropEvent(QDropEvent *event)
{
#ifdef QT_KATIE
    if (e->provides("application/x-my-uri")) {
#else
    if (e->mimeData()->hasFormat(QLatin1String("application/x-my-uri"))) {
#endif
         qDebug() << "Uh, oh..";
    }
}
```

