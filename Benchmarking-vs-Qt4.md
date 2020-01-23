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

In addition to the benchmarks the toolkits provide you can use [qtperf](https://github.com/fluxer/qtperf) and compare vs both Qt4 and Qt5. Here are the results as of Thu 23 Jan 2020:
```
-------------------------------------
Katie
-------------------------------------
QLineEdit - 0.063 s
QComboBox - 0.678 s
QComboBoxEntry - 0.584 s
QSpinBox - 0.02 s
QProgressBar - 0.057 s
QPushButton - 0.021 s
QCheckbox - 0.016 s
QRadioButton - 0.058 s
QTextEdit add text - 0.416 s
QTextEdit scroll - 0.22 s
QPainter lines - 67.008 s
QPainter circles - 64.156 s
QPainter text - 6.496 s
QPainter pixmap - 0.677 s
Total: 140.470001 s
```

```
-------------------------------------
Qt4
-------------------------------------
QLineEdit - 0.161 s
QComboBox - 0.752 s
QComboBoxEntry - 0.818 s
QLineEdit - 0.161 s
QComboBox - 0.752 s
QComboBoxEntry - 0.716 s
QSpinBox - 0.079 s
QProgressBar - 0.149 s
QPushButton - 0.068 s
QCheckbox - 0.061 s
QRadioButton - 0.144 s
QTextEdit add text - 0.523 s
QTextEdit scroll - 0.419 s
QPainter lines - 76.015 s
QPainter circles - 76.53 s
QPainter text - 8.381 s
QPainter pixmap - 0.767 s
Total: 164.765001 s
```

```
-------------------------------------
Qt5
-------------------------------------
QLineEdit - 0.189 s
QComboBox - 0.704 s
QComboBoxEntry - 0.691 s
QSpinBox - 0.064 s
QProgressBar - 0.207 s
QPushButton - 0.07 s
QCheckbox - 0.069 s
QRadioButton - 0.162 s
QTextEdit add text - 0.276 s
QTextEdit scroll - 0.215 s
QPainter lines - 82.494 s
QPainter circles - 82.557 s
QPainter text - 9.555 s
QPainter pixmap - 0.831 s
Total: 178.084 s
```