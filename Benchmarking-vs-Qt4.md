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

The script will print results for each common test aswell as total score. Note that it runs fixed number of iterations and the tests may take longer or shorter than usual. The measure used is CPU ticks, not wall-time. For tips about running benchmarks see the benchmarks [README](https://raw.githubusercontent.com/fluxer/katie/master/tests/benchmarks/README). Since Katie relies on X11 performance may vary depending on the video driver and its options, including [Direct Rendering Infrastructure](https://en.wikipedia.org/wiki/Direct_Rendering_Infrastructure) version.

Aside from comparing results from other projects you can use the script to compare test results from different checkouts of Katie in case you want to see how a change affects performance. To do that you will need two copies of Katie, one for each checkout you want to compare. Build them and compare as noted above.

In addition to the benchmarks the toolkits provide you can use [qtperf](https://github.com/fluxer/qtperf) and compare vs both Qt4 and Qt5. Here are the results as of 18 Jun 2020:
```
-------------------------------------
Katie
-------------------------------------
QLineEdit - 0.066 s
QComboBox - 0.898 s
QComboBoxEntry - 0.755 s
QSpinBox - 0.02 s
QProgressBar - 0.11 s
QPushButton - 0.023 s
QCheckbox - 0.025 s
QRadioButton - 0.064 s
QTextEdit add text - 0.474 s
QTextEdit scroll - 0.256 s
QPainter lines - 64.464 s
QPainter circles - 63.595 s
QPainter text - 11.024 s
QPainter pixmap - 0.658 s
Total: 142.432007 s
```

```
-------------------------------------
Qt4
-------------------------------------
QLineEdit - 0.158 s
QComboBox - 0.975 s
QComboBoxEntry - 0.947 s
QSpinBox - 0.077 s
QProgressBar - 0.223 s
QPushButton - 0.077 s
QCheckbox - 0.072 s
QRadioButton - 0.145 s
QTextEdit add text - 0.546 s
QTextEdit scroll - 0.401 s
QPainter lines - 72.71 s
QPainter circles - 73.131 s
QPainter text - 12.669 s
QPainter pixmap - 0.734 s
Total: 162.865012 s
```

```
-------------------------------------
Qt5
-------------------------------------
QLineEdit - 0.188 s
QComboBox - 0.699 s
QComboBoxEntry - 0.686 s
QSpinBox - 0.064 s
QProgressBar - 0.206 s
QPushButton - 0.069 s
QCheckbox - 0.068 s
QRadioButton - 0.159 s
QTextEdit add text - 0.279 s
QTextEdit scroll - 0.209 s
QPainter lines - 77.496 s
QPainter circles - 77.664 s
QPainter text - 9.009 s
QPainter pixmap - 0.785 s
Total: 167.581005 s
```