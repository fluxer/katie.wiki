To easy comparing benchmark results a [script](https://raw.githubusercontent.com/fluxer/katie/master/scripts/benchcompare.py) is provided. You must obtain a copy of both Katie and Qt4. Often benchmarks and tests require private headers so it is easier to build both projects, or just the tests you want to execute, however due to runtime requirements you may have to change certain configuration options such as build time RPATH, aswell as environmental variables such as `LD_LIBRARY_PATH`, `QT_PLUGIN_PATH` and `QML_IMPORT_PATH`. The following should do if you have Katie and Qt4 installed on the system:

```
cd ~
git clone --depth=1 git://github.com/fluxer/katie
mkdir -pv katie/build
cd katie/build
cmake ../ -DCMAKE_SKIP_RPATH=FALSE -DKATIE_TESTS=ON -DKATIE_BENCHMARKS=ON \
    -DCMAKE_BUILD_TYPE=Release
make -C tests/benchmarks/core/tools/qbytearray
```

```
cd ~
git clone --depth=1 git://github.com/qt/qt
cd qt
sed 's|QT3_SUPPORT|QT_BUILD_INTERNAL|' -i src/corelib/io/qdatastream.h
sed 's|QT3_SUPPORT|QT_BUILD_INTERNAL|' -i src/corelib/io/qdatastream.cpp
./configure -opensource -confirm-license -release -rpath -developer-build \
    -nomake examples -nomake demos -nomake doc -no-qt3support -no-webkit \
    -no-xmlpatterns -no-opengl -no-phonon -no-multimedia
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

In addition to the benchmarks the toolkits provide you can use [qtperf](https://github.com/fluxer/qtperf) and compare vs both Qt4 and Qt5. Here are the results as of 31 Jul 2020:
```
-------------------------------------|-------------------------------------|-------------------------------------
 Katie (DRI-2)                       | Katie (DRI-3)                       | Katie (DRI-3 with compositor)
-------------------------------------|-------------------------------------|-------------------------------------
 QLineEdit - 0.065 s                 | QLineEdit - 0.061 s                 | QLineEdit - 0.073 s
 QComboBox - 0.393 s                 | QComboBox - 0.385 s                 | QComboBox - 0.92 s
 QComboBoxEntry - 0.333 s            | QComboBoxEntry - 0.335 s            | QComboBoxEntry - 0.914 s
 QSpinBox - 0.016 s                  | QSpinBox - 0.016 s                  | QSpinBox - 0.029 s
 QProgressBar - 0.077 s              | QProgressBar - 0.085 s              | QProgressBar - 0.061 s
 QPushButton - 0.017 s               | QPushButton - 0.018 s               | QPushButton - 0.024 s
 QCheckbox - 0.017 s                 | QCheckbox - 0.019 s                 | QCheckbox - 0.021 s
 QRadioButton - 0.051 s              | QRadioButton - 0.052 s              | QRadioButton - 0.048 s
 QTextEdit add text - 0.321 s        | QTextEdit add text - 0.324 s        | QTextEdit add text - 0.329 s
 QTextEdit scroll - 0.141 s          | QTextEdit scroll - 0.148 s          | QTextEdit scroll - 0.295 s
 QPainter lines - 31.316 s           | QPainter lines - 28.877 s           | QPainter lines - 23.309 s
 QPainter circles - 31.609 s         | QPainter circles - 28.654 s         | QPainter circles - 24.438 s
 QPainter text - 3.382 s             | QPainter text - 3.371 s             | QPainter text - 3.428 s
 QPainter pixmap - 0.309 s           | QPainter pixmap - 0.272 s           | QPainter pixmap - 0.216 s
 Total: 68.047007 s                  | Total: 62.616997 s                  | Total: 53.105000 s
```

```
-------------------------------------|-------------------------------------|-------------------------------------
 Qt4 (DRI-2)                         | Qt4 (DRI-3)                         | Qt4 (DRI-3 with compositor)
-------------------------------------|-------------------------------------|-------------------------------------
 QLineEdit - 0.092 s                 | QLineEdit - 0.068 s                 | QLineEdit - 0.078 s
 QComboBox - 0.468 s                 | QComboBox - 0.421 s                 | QComboBox - 0.574 s
 QComboBoxEntry - 0.485 s            | QComboBoxEntry - 0.393 s            | QComboBoxEntry - 0.576 s
 QSpinBox - 0.033 s                  | QSpinBox - 0.018 s                  | QSpinBox - 0.031 s
 QProgressBar - 0.109 s              | QProgressBar - 0.082 s              | QProgressBar - 0.066 s
 QPushButton - 0.034 s               | QPushButton - 0.023 s               | QPushButton - 0.032 s
 QCheckbox - 0.034 s                 | QCheckbox - 0.019 s                 | QCheckbox - 0.027 s
 QRadioButton - 0.081 s              | QRadioButton - 0.048 s              | QRadioButton - 0.061 s
 QTextEdit add text - 0.239 s        | QTextEdit add text - 0.211 s        | QTextEdit add text - 0.253 s
 QTextEdit scroll - 0.17 s           | QTextEdit scroll - 0.148 s          | QTextEdit scroll - 0.199 s
 QPainter lines - 23.873 s           | QPainter lines - 23.774 s           | QPainter lines - 25.52 s
 QPainter circles - 23.891 s         | QPainter circles - 22.678 s         | QPainter circles - 25.793 s
 QPainter text - 4.867 s             | QPainter text - 3.496 s             | QPainter text - 5.126 s
 QPainter pixmap - 0.242 s           | QPainter pixmap - 0.234 s           | QPainter pixmap - 0.263 s
 Total: 54.618003 s                  | Total: 51.612998 s                  | Total: 58.598999 s
```

```
-------------------------------------|-------------------------------------|-------------------------------------
 Qt5 (DRI-2)                         | Qt5 (DRI-3)                         | Qt5 (DRI-3 with compositor)
-------------------------------------|-------------------------------------|-------------------------------------
QLineEdit - 0.089 s                  | QLineEdit - 0.059 s                 | QLineEdit - 0.058 s
QComboBox - 0.357 s                  | QComboBox - 0.314 s                 | QComboBox - 0.535 s
QComboBoxEntry - 0.352 s             | QComboBoxEntry - 0.307 s            | QComboBoxEntry - 0.559 s
QSpinBox - 0.024 s                   | QSpinBox - 0.02 s                   | QSpinBox - 0.031 s
QProgressBar - 0.096 s               | QProgressBar - 0.066 s              | QProgressBar - 0.087 s
QPushButton - 0.031 s                | QPushButton - 0.017 s               | QPushButton - 0.025 s
QCheckbox - 0.033 s                  | QCheckbox - 0.015 s                 | QCheckbox - 0.025 s
QRadioButton - 0.085 s               | QRadioButton - 0.041 s              | QRadioButton - 0.061 s
QTextEdit add text - 0.144 s         | QTextEdit add text - 0.157 s        | QTextEdit add text - 0.142 s
QTextEdit scroll - 0.14 s            | QTextEdit scroll - 0.088 s          | QTextEdit scroll - 0.081 s
QPainter lines - 28.935 s            | QPainter lines - 24.076 s           | QPainter lines - 29.184 s
QPainter circles - 29.248 s          | QPainter circles - 23.455 s         | QPainter circles - 29.515 s
QPainter text - 4.006 s              | QPainter text - 2.796 s             | QPainter text - 4.079 s
QPainter pixmap - 0.298 s            | QPainter pixmap - 0.24 s            | QPainter pixmap - 0.302 s
Total: 63.837997                     | Total: 51.650999 s                  | Total: 64.684004 s
```