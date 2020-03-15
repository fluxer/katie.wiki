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

The script will print results for each common test aswell as total score. Note that it runs fixed number of iterations and the tests may take longer or shorter than usual. The measure used is CPU ticks, not wall-time. For tips about running benchmarks see the benchmarks [README](https://raw.githubusercontent.com/fluxer/katie/master/tests/benchmarks/README).

Aside from comparing results from other projects you can use the script to compare test results from different checkouts of Katie in case you want to see how a change affects performance. To do that you will need two copies of Katie, one for each checkout you want to compare. Build them and compare as noted above.

In addition to the benchmarks the toolkits provide you can use [qtperf](https://github.com/fluxer/qtperf) and compare vs both Qt4 and Qt5. Here are the results as of Mon 9 March 2020:
```
-------------------------------------
Katie
-------------------------------------
QLineEdit - 0.065 s
QComboBox - 0.655 s
QComboBoxEntry - 0.575 s
QSpinBox - 0.022 s
QProgressBar - 0.054 s
QPushButton - 0.018 s
QCheckbox - 0.019 s
QRadioButton - 0.06 s
QTextEdit add text - 0.444 s
QTextEdit scroll - 0.244 s
QPainter lines - 64.079 s
QPainter circles - 59.33 s
QPainter text - 6.086 s
QPainter pixmap - 0.65 s
Total: 132.301 s
```

```
-------------------------------------
Qt4
-------------------------------------
QLineEdit - 0.165 s
QComboBox - 0.757 s
QComboBoxEntry - 0.71 s
QSpinBox - 0.078 s
QProgressBar - 0.148 s
QPushButton - 0.066 s
QCheckbox - 0.06 s
QRadioButton - 0.143 s
QTextEdit add text - 0.507 s
QTextEdit scroll - 0.393 s
QPainter lines - 71.719 s
QPainter circles - 72.063 s
QPainter text - 7.763 s
QPainter pixmap - 0.724 s
Total: 155.296 s
```

```
-------------------------------------
Qt5
-------------------------------------
QLineEdit - 0.202 s
QComboBox - 0.71 s
QComboBoxEntry - 0.689 s
QSpinBox - 0.064 s
QProgressBar - 0.207 s
QPushButton - 0.07 s
QCheckbox - 0.069 s
QRadioButton - 0.163 s
QTextEdit add text - 0.286 s
QTextEdit scroll - 0.211 s
QPainter lines - 77.925 s
QPainter circles - 78.037 s
QPainter text - 9.099 s
QPainter pixmap - 0.782 s
Total: 168.514 s
```