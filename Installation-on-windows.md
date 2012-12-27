Before you are able to compile csv2xls you need to

1. Install MinGW,
2. Install xlslib,
3. Install libcsv.

Then follow this example by changing the paths to your needs:

We assume this folder is unzipped and its path is 'C:\csv2xls-0.0.0'.
Open MSYS console and type

    cd  /C/csv2xls-0.0.0
    ./configure
    make
    make install-strip

The 'csv2xls.exe' will be installed in 'C:\MinGW\msys\1.0\local\bin'.
It will be a static compiled binary which you can copy/move into
a path of your choice.