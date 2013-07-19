If You want to have UTF-8 support for csv2xls, You need to compile xlslib with libiconv before compiling csv2xls.

1. Install MinGW,
2. Install libiconv,
3. Install xlslib,
4. Install libcsv.

## Install libiconv
Download latest release from http://ftp.gnu.org/pub/gnu/libiconv/. 
We assume the files are unzipped and its path is 'C:\libiconv-0.0.0'.
Open MSYS console and type

    cd  /C/libiconv-0.0.0
    ./configure --enable-static --disable-shared --disable-nls
    make
    make install

Its recommended to compile static only, because we don't want to struggle with missing DLLs later.
## Install xlslib
Download latest release from http://sourceforge.net/projects/xlslib/.
We assume the files are unzipped and its path is 'C:\xlslib'.
Open MSYS console and type

    cd  /C/xlslib/xlslib
    ./configure --disable-shared

If you scroll through the output, You may see

    checking iconv.h useability .. no
    checking iconv.h presence .. no

You have to tell where to find iconv:

    export CPPFLAGS=-I/local/include
    export LDFLAGS=-L/local/lib
    export LIBS=-lstdc++
    ./configure --disable-shared

The `LIBS` may be necessary, otherwise `make` will fail later.
Now You will see in configure output

    checking iconv.h useability .. yes
    checking iconv.h presence .. yes
    checking for iconv.h .. yes
    checking for iconv .. no
    checking for iconv in -liconv .. yes

This looks good. Now we can  compile xlslib with libiconv support    

    make
    make install

## Install libcsv
Download latest release from http://sourceforge.net/projects/libcsv/.
We assume the files are unzipped and its path is 'C:\libcsv-0.0.0'.
Open MSYS console and type

    cd  /C/libcsv-0.0.0
    ./configure
    make
    make install


## Install csv2xls
Download latest release from https://github.com/ferkulat/csv2xls/tags.
We assume this folder is unzipped and its path is 'C:\csv2xls-0.0.0'.
Open MSYS console and type

    cd  /C/csv2xls-0.0.0
    export LIBS=-liconv
    export LDFLAGS=-L/local/lib
    ./configure
    make
    make install-strip

The 'csv2xls.exe' will be installed in 'C:\MinGW\msys\1.0\local\bin'.
It will be a static compiled binary which you can copy/move into
a path of your choice.