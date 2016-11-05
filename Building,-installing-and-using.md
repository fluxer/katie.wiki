## Requirements
The following software is required to build the project:
- [Git](https://git-scm.com/)
- [CMake](https://cmake.org/)
- C++ compiler which supports C++11, GCC and CLang are the only compilers supported right now
- Platform dependent threads implementation
- [zlib](http://zlib.net)
- [OpenSSL](http://openssl.org)*

The following software is recommended to build the project:
- [Python](https://www.python.org/)
- Standard C library specific Network Information Service (NIS) implementation
- [libpng](http://www.libpng.org/pub/png/libpng.html)
- [libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/)*
- [libtiff](http://www.remotesensing.org/libtiff/)
- [libmng](http://sourceforge.net/projects/libmng/)
- [nas](http://www.radscan.com/nas.html)
- [iconv](http://www.gnu.org/software/libiconv/)
- [CUPS](http://www.cups.org)
- [Freetype](http://www.freetype.org)
- [Fontconfig](http://www.freedesktop.org/wiki/Software/fontconfig)
- [ICU](http://site.icu-project.org/)
- [glib](https://developer.gnome.org/glib)
- [DBus](http://www.freedesktop.org/wiki/Software/dbus)
- [GTK](http://www.gtk.org) (v2)
- [GConf](https://projects.gnome.org/gconf/) (v2)
- Platform dependent EGL implementation
- Platform dependent OpenGL implementation
- [UnixODBC](http://www.unixodbc.org)*
- [PostgreSQL](http://www.postgresql.org)
- [MySQL](http://www.mysql.com)*
- [Sqlite](https://www.sqlite.org/)
- Resolv (part of the standard C library)
- NSL (part of the standard C library)

*_The software mentioned has know alternative(s) which is also supported, such as [LibreSSL](https://www.libressl.org/) which is almost a drop-in replacement for OpenSSL or [MariaDB](https://mariadb.org/) as an alternative to MySQL._

## Building
- Learn how to take advantage of the [flexible](The-build-system) [build system](https://cmake.org/)
- If size matters build with `MinSizeRel` as `CMAKE_BUILD_TYPE`, LTO and no exceptions
- If time and disk space for building matters build with `KATIE_ALLINONE` set to `ON`
- Create packages via `cpack`, `make package` or a native package via the provided package files for various [distributions](https://en.wikipedia.org/wiki/Linux_distribution)

### [Debian](https://www.debian.org/)
```
git clone --depth=1 git://github.com/fluxer/katie
cd katie
ln -sv package/debian .
dpkg-buildpackage -nc -b
sudo dpkg -i ../katie-git*.deb
```

### [Arch Linux](https://www.archlinux.org/)
```
git clone --depth=1 git://github.com/fluxer/katie
cd katie/package/archlinux
makepkg -s
sudo pacman -U katie-git*.pkg.tar.xz
```

### other [UNIX](https://en.wikipedia.org/wiki/Unix)-like system
```
git clone --depth=1 git://github.com/fluxer/katie
mkdir -pv katie/build
cd katie/build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DKATIE_LDCONF_FULL=/etc/ld.so.conf.d -DKATIE_PROFILE_FULL=/etc/profile.d
make 
sudo make install
```

#### Post installation
- Run `sudo ldconfig` so that the libraries paths are cached, systems using [musl libc](http://www.musl-libc.org/) or [uclibc](https://www.uclibc.org/) may not require this step
- Login and logout so that the project specific [Shell](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) profile file has effect

## Using
- Watch out for tools/scripts that alter environmental variables (e.g. sudo) such as `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`:
```
echo $LD_LIBRARY_PATH
echo $PKG_CONFIG_PATH
```

- Verify the installation:
```
echo '#include <QDebug>

int main(int argc, char *argv[])
{
    qDebug() << "<insert kool joke here>";
    return 0;
}' > kk.cpp
g++ kk.cpp $(pkg-config --cflags --libs KtCore) -std=c++11 -o kk
./kk
```

- Report any issues and suggestions you may have
