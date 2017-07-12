Download and install:

 - gbdk [***2.95-3***](https://sourceforge.net/projects/gbdk/files/gbdk-win32/2.95-3/) Create and env var GBDK_HOME pointing to the installation path
 - [***msys***](https://sourceforge.net/projects/mingw-w64/files/External%20binary%20packages%20%28Win64%20hosted%29/MSYS%20%2832-bit%29/MSYS-20111123.zip/download) anywhere but add the folder msys/bin to your Path environment var
 - [***Make for Windows***](http://gnuwin32.sourceforge.net/packages/make.htm)* anywhere but add the folder bin to your Path **BEFORE** msys/bin
 - [***SDCC***](https://sourceforge.net/projects/sdcc/files/sdcc-win64/3.6.0/sdcc-3.6.0-x64-setup.exe/download), make sure you check the option "add to PATH environment variable" when prompted
 - [***BGB***](http://bgb.bircd.org/) on GBDK_HOME\bin
 - [***mod2gbt***](https://github.com/Zal0/gbt-player/raw/gbdk-n/legacy_gbdk/mod2gbt/mod2gbt.exe) on GBDK_HOME\bin
 - [***Game Boy Map Builder***](http://www.devrs.com/gb/hmgd/gbmb.html) on c:\gbdk\tools\gbmb18
 - [***Game Boy Tile Designer***](http://www.devrs.com/gb/hmgd/gbtd.html) on c:\gbdk\tools\gbtd22
 - ***This repo***, anywhere but create an env var called ZGB_PATH pointing the common folder eg: c:\ZGB\common
 - [***Microsoft Visual Studio Community Edition***](https://www.visualstudio.com/downloads/) (optional)

*The make that comes with msys doesn't print any linker error messages and that's why you need to download make for windows too.