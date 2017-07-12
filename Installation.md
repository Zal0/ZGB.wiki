Download the next programs
------------------------------------------------------------------------

 - [***This repo***](https://github.com/Zal0/ZGB)
 - gbdk [***2.95-3***](https://sourceforge.net/projects/gbdk/files/gbdk-win32/2.95-3/) 
 - [***msys***](https://sourceforge.net/projects/mingw-w64/files/External%20binary%20packages%20%28Win64%20hosted%29/MSYS%20%2832-bit%29/MSYS-20111123.zip/download)
 - [***Make for Windows***](http://gnuwin32.sourceforge.net/packages/make.htm)*
 - [***SDCC***](https://sourceforge.net/projects/sdcc/files/sdcc-win64/3.6.0/sdcc-3.6.0-x64-setup.exe/download)
 - [***BGB***](http://bgb.bircd.org/) on gbdk\bin\bgb
 - [***mod2gbt***](https://github.com/Zal0/gbt-player/raw/gbdk-n/legacy_gbdk/mod2gbt/mod2gbt.exe) on gbdk\bin
 - [***Game Boy Map Builder***](http://www.devrs.com/gb/hmgd/gbmb.html)
 - [***Game Boy Tile Designer***](http://www.devrs.com/gb/hmgd/gbtd.html)
 - [***Microsoft Visual Studio Community Edition***](https://www.visualstudio.com/downloads/) (optional)

**The make that comes with msys doesn't print any linker error messages and that's why you need to download make for windows too.*
 
 

Add the following folders to your ***Path*** env var
----------------------------------------------------

 In this order:
 
 - make-3.81-bin\bin 
 - msys/bin
 - sdcc/bin

[This might help you](https://www.computerhope.com/issues/ch000549.htm)

Create the next **environment vars**
------------------------------------

 - GBDK_HOME: pointing to the root folder of the gbdk eg: c:\gbdk
 - ZGB_PATH: pointing to the common folder of ZGB eg: c:\ZGB\common