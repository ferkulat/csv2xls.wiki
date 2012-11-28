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

