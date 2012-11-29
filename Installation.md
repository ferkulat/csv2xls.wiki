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