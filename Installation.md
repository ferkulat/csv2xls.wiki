## In general

### Download 
csv2xls from [[Tags|https://github.com/ferkulat/csv2xls/tags]]

### Dependencies
Before you can compile csv2xls, you need following packages installed:
* xlslib: http://sourceforge.net/projects/xlslib/
* libcsv: http://sourceforge.net/projects/libcsv/
* autoconf
* automake
* make
* gcc or clang

### Compile
Unpack and in this folder do
 
        ./bootstrap.sh
        ./configure --prefix=/usr
        make
        make install
Maybe you will have to set a different prefix in configure line.
### Crosscompile a Windows binary on linux
Mingw will have to be installed properly.
In the folder type:

    ./bootstrap.sh
    bash mingwbuild.sh
In this script its assumed that mingw is in path `/usr/i486-mingw32/` and we want to compile a staticaly linked binary.
If needed, change the parameters in `mingwbuild.sh`.

### Arch linux
#### Linux binary
1. If you dont know how to build and install packages from AUR, read first the [Wiki](https://wiki.archlinux.org/index.php/AUR)
2. Install [libcsv](https://aur.archlinux.org/packages/libcsv/) and [xlslib](https://aur.archlinux.org/packages/xlslib/)
3. The csv2xls PKGBUILD is available on [AUR](https://aur.archlinux.org/packages.php?ID=64274) or [git](https://github.com/ferkulat/csv2xls/blob/package/arch_linux/csv2xls/PKGBUILD)

#### Windows binary
Install `mingw32-gcc`

Build and Install from AUR:
* [mingw32-libcsv](https://aur.archlinux.org/packages/mingw32-libcsv/)
* [mingw32-xlslib](https://aur.archlinux.org/packages/mingw32-xlslib/)
* In the csv2xls source folder type:

        ./bootstrap.sh
        bash mingwbuild.sh

`csv2xls.exe` will be in `src` of source folder.