## Pre-build packages
Packages for Debian provided [here](https://github.com/fluxer/katana-debian), contributions welcome.

## Status
[![Build status](https://ci.appveyor.com/api/projects/status/00tbve241ly8bp5c?svg=true)](https://ci.appveyor.com/project/fluxer/katie)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/fluxer/katie.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/fluxer/katie/alerts/)

The following tests are known to fail depending on the system locale:
```
tst_qhostinfo
tst_qtemporaryfile
```

The following tests are known to fail on any BSD host:
```
tst_qdatetime
tst_qvariant
tst_qwaitcondition
```

The following tests are known to fail on Linux host with [musl libc](http://musl.libc.org/):
```
tst_qdatetime
tst_qvariant
```

## Requirements
The following software is required to build the project:
- [Git](https://git-scm.com/)
- [CMake](https://cmake.org/)
- C++ compiler which supports C++11, only [GCC](https://gcc.gnu.org/) and [Clang](https://clang.llvm.org/) are supported
- Platform dependent threads implementation
- [zlib](https://zlib.net)
- [zstd](https://facebook.github.io/zstd/)
- [OpenSSL](https://www.openssl.org/)*
- [X11/X.Org](https://www.x.org/wiki/)
- [Freetype](https://www.freetype.org)
- [ICU](http://site.icu-project.org/)
- [PCRE](https://www.pcre.org/)
- [libpng](http://www.libpng.org/pub/png/libpng.html)
- [Sqlite](https://www.sqlite.org/index.html)

The following software is recommended:
- [libjpeg-turbo](https://libjpeg-turbo.virtualgl.org/)*
- [libtiff](http://www.libtiff.org/)
- [CUPS](https://www.cups.org)
- [Fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig)
- [D-Bus](https://www.freedesktop.org/wiki/Software/dbus)
- [UnixODBC](http://www.unixodbc.org)*
- [PostgreSQL](https://www.postgresql.org)
- [MySQL](https://www.mysql.com)*
- [gettext](https://www.gnu.org/software/gettext/gettext.html)
- ExecInfo (part of the standard C library)
- [xdg-utils](https://www.freedesktop.org/wiki/Software/xdg-utils/)

The following software is required to cross-build the project:
- [QEMU](https://www.qemu.org/)

*_The software mentioned has know alternative(s) which is also supported, such as [LibreSSL](https://www.libressl.org/) which is almost a drop-in replacement for OpenSSL, [JPEG 9](http://www.infai.org/jpeg) as an alternative to libjpeg-turbo, [iODBC](http://www.iodbc.org) as an alternative to UnixODBC or [MariaDB](https://mariadb.org/) as an alternative to MySQL._

## Building
- Learn how to take advantage of the [flexible](The-build-system) [build system](https://cmake.org/)
- If performance matters build with `Release` as `CMAKE_BUILD_TYPE`, `CMAKE_UNITY_BUILD` set to `ON` and `-ffast-math -fno-exceptions` in `CXXFLAGS`
- If size matters build with `MinSizeRel` as `CMAKE_BUILD_TYPE` and `-flto -fno-exceptions` in `CXXFLAGS`
- If time and disk space for building matters build with `CMAKE_UNITY_BUILD` set to `ON`
- Create native package via the provided [package files](https://github.com/fluxer/katie/tree/master/package)

 _:warning: `CMAKE_UNITY_BUILD` build option will raise the memory required for building the GUI component to 2Gb (if not more) when the build type is `RelWithDebInfo` (which is the default) and even more when it is `Debug`. You can tweak the requirement by overriding `CMAKE_UNITY_BUILD_BATCH_SIZE` as CMake argument, however that loses most of the benefits that the `CMAKE_UNITY_BUILD` option may provide such as reduced build time and catching [One Definition Rule (ODR)](https://en.wikipedia.org/wiki/One_Definition_Rule) issues._

_:warning: On OpenIndiana 5.11 mere `ucnv_countAvailable()` call causes core dump, this means it is unlikely you will be able to build and use it on that platform unless the issue is solved by the platform or ICU maintainers._

### [Debian](https://www.debian.org/)
```
sudo apt-get update
sudo apt-get install git build-essential

git clone --depth=1 git://github.com/fluxer/katie
cd katie
ln -sv package/debian .
sudo apt-get build-dep .
dpkg-buildpackage -uc -nc -b --no-sign
sudo dpkg -i ../katie-git*.deb
```

### [Arch Linux](https://www.archlinux.org/)
```
pacman -Syu git

git clone --depth=1 git://github.com/fluxer/katie
cd katie/package/archlinux
makepkg -s
sudo pacman -U katie-git*.pkg.tar.xz
```

### [Fedora](https://getfedora.org/)
```
sudo dnf install git rpmdevtools

cd ~
git clone --depth=1 git://github.com/fluxer/katie
cd katie/package/fedora
rpmdev-setuptree
rmdir -v ~/rpmbuild/BUILD
ln -vs ~/katie ~/rpmbuild/BUILD
sudo dnf install $(grep BuildRequires katie.spec | sed 's|BuildRequires:||g')
rpmbuild -bb katie.spec
sudo dnf install ~/rpmbuild/RPMS/*/katie-*.rpm
```

### [FreeBSD](https://www.freebsd.org/)
_:warning:You will need administrator (root) permissions to install packages and update the ports snapshot_
```
pkg install git-lite
portsnap auto

git clone --depth=1 git://github.com/fluxer/katie
cd katie/package/freebsd
make build-depends-list | cut -c 12- | xargs pkg install -y
make makesum
make build
make package
make install
```

### [OpenBSD](https://www.openbsd.org/)
_:warning:You will need administrator (root) permissions to install packages and update the ports snapshot_
```
pkg_add git
cd /usr
ftp https://cdn.openbsd.org/pub/OpenBSD/$(uname -r)/ports.tar.gz
tar xzf ports.tar.gz

cd ~
git clone --depth=1 git://github.com/fluxer/katie
mkdir -p /usr/ports/mystuff/devel/
cp -vr $(pwd)/katie/package/openbsd /usr/ports/mystuff/devel/katie
cd /usr/ports/mystuff/devel/katie
make makesum
make build
make package
make install
```

### [NetBSD](https://www.netbsd.org/)
_:warning:You will need administrator (root) permissions to install packages and update the ports snapshot_
```
pkgin install git
ftp ftp://ftp.NetBSD.org/pub/pkgsrc/current/pkgsrc.tar.gz
tar -xzf pkgsrc.tar.gz -C /usr

git clone --depth=1 git://github.com/fluxer/katie
cp -vr $(pwd)/katie/package/netbsd /usr/pkgsrc/devel/katie
cd /usr/pkgsrc/devel/katie
make build-depends-list | xargs pkgin -y install
make makesum
make build
make package
make install
```

### [DragonFly BSD](https://www.dragonflybsd.org/)
_:warning:You will need administrator (root) permissions to install packages and update the ports snapshot_
```
pkg install git-lite
cd /usr
make dports-create-shallow

cd ~
git clone --depth=1 git://github.com/fluxer/katie
cp -vr $(pwd)/katie/package/freebsd /usr/dports/devel/katie
cd /usr/dports/devel/katie
make build-depends-list | cut -c 13- | xargs pkg install -y
make makesum
make build
make package
make install
```

### other [UNIX](https://en.wikipedia.org/wiki/Unix)-like system
```
git clone --depth=1 git://github.com/fluxer/katie
mkdir -pv katie/build
cd katie/build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr
make 
sudo make install
```

## Cross-building

 _:warning: Before you attempt to use the steps bellow, consider using clean chroot environment. [arch-bootstrap](https://wiki.archlinux.org/index.php/Install_Arch_Linux_from_existing_Linux) and [Debootstrap](https://wiki.debian.org/Debootstrap) for an example can setup one. Debootstrap can [create usable chroot environments](https://wiki.debian.org/ArmHardFloatChroot) for non-native (to the host system) architectures aswell meaning you can avoid many cross-compilation issues however it has the downside of being much slower due to emulation of CPU instructions for every process, not just the tools which are run during the build stage (`moc`, `uic` and `rcc`), and not supporting all CPU instructions that may be required by the processes._

### [Debian](https://www.debian.org/)

```
sudo dpkg --add-architecture armhf
sudo apt-get update
sudo apt-get install git crossbuild-essential-armhf qemu-user-static

git clone --depth=1 git://github.com/fluxer/katie
cd katie
ln -sv package/debian .
sudo apt-get build-dep -a armhf .
dpkg-buildpackage -uc -nc -b --no-sign -a armhf
sudo dpkg -i ../katie-git*.deb
```

## Post installation
- Run `sudo ldconfig` so that the libraries paths are cached, systems using [musl libc](http://musl.libc.org/), [uClibc](https://www.uclibc.org/) or [uClibc-ng](https://uclibc-ng.org/) do not require this step
- Logout and login so that the project specific [Shell](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) profile file has effect, note that the file requires the Shell to be login or the profile file to be sourced from the Shell specific config (e.g. `~/.bashrc` or `~/.ashrc`)

## Using
- Watch out for tools/scripts that alter environmental variables (e.g. sudo) such as `PATH`, `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH` and ensure that the binaries, libraries, etc. can be located by other projects in the environment you will be building and using them:
```
echo $PATH
echo $LD_LIBRARY_PATH
echo $PKG_CONFIG_PATH
```

If the project files are no installed in one of the locations printed by the code above or the fallback that is used (empty means fallback, e.g set when building Bash, GNU libc, pkg-config) then you will have to tinker with your system.

- Verify the installation:
```
echo '#include <QDebug>

QT_USE_NAMESPACE

int main()
{
    qDebug() << "<insert kool joke here>";
    return 0;
}' > kk.cpp
g++ kk.cpp $(pkg-config --cflags --libs KtCore) -std=c++11 -o kk
./kk
```

- Report any issues and suggestions you may have