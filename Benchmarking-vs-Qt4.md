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
./configure -opensource -confirm-license -rpath -release -nomake examples \
    -nomake demos -nomake doc -no-qt3support -no-webkit -no-xmlpatterns \
    -no-opengl -no-phonon -no-multimedia
make -C src/tools/bootstrap
make -C src/tools/moc
make -C src/tools/rcc
make -C src/tools/uic
make -C src/corelib
make -C src/testlib
cd tests/benchmarks/corelib/tools/qbytearray
~/qt/bin/qmake && make
```

```
~/katie/scripts/benchcompare.py \
    ~/katie/build/tests/benchmarks/core/tools/qbytearray/tst_bench_qbytearray \
    ~/qt/tests/benchmarks/corelib/tools/qbytearray/tst_bench_qbytearray
```

The script will print results for each common test aswell as total score. Note that it runs fixed number of iterations and the tests may take longer or shorter than usual. The measure used is CPU ticks, not wall-time. For tips about running benchmarks see the benchmarks [README](https://raw.githubusercontent.com/fluxer/katie/master/tests/benchmarks/README).

Aside from comparing results from other projects you can use the script to compare test results from different checkouts of Katie in case you want to see how a change affects performance. To do that you will need two copies of Katie, one for each checkout you want to compare. Build them and compare as noted above.

In addition to the benchmarks the toolkits provide you can use [qtperf](https://github.com/fluxer/qtperf) and compare vs both Qt4 and Qt5. Here are the results as of Wed 27 Nov 2019:
```
-------------------------------------
Katie
-------------------------------------
QLineEdit - 0.061 s
QComboBox - 0.599 s
QComboBoxEntry - 0.556 s
QSpinBox - 0.019 s
QProgressBar - 0.051 s
QPushButton - 0.019 s
QCheckbox - 0.017 s
QRadioButton - 0.057 s
QTextEdit add text - 0.377 s
QTextEdit scroll - 0.216 s
QPainter lines - 70.543 s
QPainter circles - 70.204 s
QPainter text - 7.004 s
QPainter pixmap - 0.69 s
Total: 150.412994 s
```

```
-------------------------------------
Qt4
-------------------------------------
QLineEdit - 0.164 s
QComboBox - 0.913 s
QComboBoxEntry - 0.85 s
QSpinBox - 0.079 s
QProgressBar - 0.145 s
QPushButton - 0.067 s
QCheckbox - 0.083 s
QRadioButton - 0.167 s
QTextEdit add text - 0.521 s
QTextEdit scroll - 0.437 s
QPainter lines - 79.238 s
QPainter circles - 79.673 s
QPainter text - 8.664 s
QPainter pixmap - 0.799 s
Total: 171.800007 s
```

```
-------------------------------------
Qt5
-------------------------------------
QLineEdit - 0.186 s
QComboBox - 0.718 s
QComboBoxEntry - 0.719 s
QSpinBox - 0.064 s
QProgressBar - 0.205 s
QPushButton - 0.07 s
QCheckbox - 0.07 s
QRadioButton - 0.161 s
QTextEdit add text - 0.287 s
QTextEdit scroll - 0.22 s
QPainter lines - 84.837 s
QPainter circles - 84.953 s
QPainter text - 9.755 s
QPainter pixmap - 0.857 s
Total: 183.101995 s
```