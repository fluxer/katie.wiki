To easy comparing benchmark results a [script](https://raw.githubusercontent.com/fluxer/katie/master/scripts/benchcompare.py) is provided. You must obtain a copy of both Katie and Qt4. Often benchmarks and tests require private headers so it is easier to build both projects, or just the tests you want to execute, however due to runtime requirements you may have to change certain configuration options such as build time RPATH, aswell as environmental variables such as `LD_LIBRARY_PATH`, `QT_PLUGIN_PATH` and `QML_IMPORT_PATH`. The following should do if you have Katie and Qt4 installed on the system:

```
cd ~
git clone --depth=1 git://github.com/fluxer/katie
mkdir -pv katie/build
cd katie/build
cmake ../ -DCMAKE_SKIP_RPATH=FALSE -DKATIE_TESTS=ON -DKATIE_BENCHMARKS=ON -DCMAKE_BUILD_TYPE=Release
make -C tests/benchmarks/core/tools/qbytearray
```

```
cd ~
git clone --depth=1 git://github.com/qt/qt
cd qt
sed 's|QT3_SUPPORT|QT_BUILD_INTERNAL|' -i src/corelib/io/qdatastream.h
sed 's|QT3_SUPPORT|QT_BUILD_INTERNAL|' -i src/corelib/io/qdatastream.cpp
./configure -opensource -confirm-license -rpath -developer-build -nomake examples \
    -nomake demos -nomake doc -no-qt3support -no-webkit -no-xmlpatterns \
    -no-opengl -no-phonon -no-multimedia
make -C src/tools/bootstrap
make -C src/tools/moc
make -C src/tools/rcc
make -C src/tools/uic
make -C src/corelib
make -C src/testlib
make -C tests/benchmarks/corelib/tools/qbytearray
```

```
~/katie/scripts/benchcompare.py \
    ~/katie/build/tests/benchmarks/core/tools/qbytearray/tst_bench_qbytearray \
    ~/qt/tests/benchmarks/corelib/tools/qbytearray/tst_bench_qbytearray
```

The script will print results for each common test aswell as total score. Note that it runs fixed number of iterations and the tests may take longer or shorter than usual. The measure used is CPU ticks, not wall-time. For tips about running benchmarks see the benchmarks [README](https://raw.githubusercontent.com/fluxer/katie/master/tests/benchmarks/README). Since Katie is relying on X11 performance may vary depending on the video driver and its options, including [Direct Rendering Infrastructure](https://en.wikipedia.org/wiki/Direct_Rendering_Infrastructure) version.

Aside from comparing results from other projects you can use the script to compare test results from different checkouts of Katie in case you want to see how a change affects performance. To do that you will need two copies of Katie, one for each checkout you want to compare. Build them and compare as noted above.

In addition to the benchmarks the toolkits provide you can use [qtperf](https://github.com/fluxer/qtperf) and compare vs both Qt4 and Qt5. Here are the results as of 20 March 2020:
```
-------------------------------------
Katie
-------------------------------------
QLineEdit - 0.082 s
QComboBox - 0.794 s
QComboBoxEntry - 0.649 s
QSpinBox - 0.023 s
QProgressBar - 0.102 s
QPushButton - 0.023 s
QCheckbox - 0.021 s
QRadioButton - 0.069 s
QTextEdit add text - 0.492 s
QTextEdit scroll - 0.258 s
QPainter lines - 63.562 s
QPainter circles - 63.553 s
QPainter text - 8.463 s
QPainter pixmap - 0.637 s
Total: 138.727982 s
```

```
-------------------------------------
Qt4
-------------------------------------
QLineEdit - 0.188 s
QComboBox - 0.924 s
QComboBoxEntry - 0.941 s
QSpinBox - 0.074 s
QProgressBar - 0.211 s
QPushButton - 0.074 s
QCheckbox - 0.069 s
QRadioButton - 0.16 s
QTextEdit add text - 0.525 s
QTextEdit scroll - 0.409 s
QPainter lines - 75.06 s
QPainter circles - 75.583 s
QPainter text - 10.09 s
QPainter pixmap - 0.755 s
Total: 165.062983 s
```

```
-------------------------------------
Qt5
-------------------------------------
QLineEdit - 0.185 s
QComboBox - 0.705 s
QComboBoxEntry - 0.663 s
QSpinBox - 0.065 s
QProgressBar - 0.205 s
QPushButton - 0.07 s
QCheckbox - 0.068 s
QRadioButton - 0.16 s
QTextEdit add text - 0.304 s
QTextEdit scroll - 0.218 s
QPainter lines - 80.102 s
QPainter circles - 80.229 s
QPainter text - 9.263 s
QPainter pixmap - 0.814 s
Total: 173.051 s
```