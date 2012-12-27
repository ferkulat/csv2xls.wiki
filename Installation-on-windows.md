You need MinGW installed. Make sure you enable 'C++' and 'MSYS' during installation process.
Not to forget: You will need to compile and install libcsv and xlslib before compiling csv2xls.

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