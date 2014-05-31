This tutorial describes, how to build: Qt 5.2.1 with OpenSSL 1.0.1g and with Angle.

1) Download sources:
* from http://qt-project.org/downloads - Qt sources
* from http://www.openssl.org/source/ - openssl-1.0.1g.tar.gz

2) Download and install dependencies:
* DirectX SDK DXSDK_Jun10.exe
http://www.microsoft.com/en-us/download/details.aspx?id=6812
If VisualStudio with SP1 was previously installed, need unnistall it: http://blogs.msdn.com/b/chuckw/archive/2011/12/09/known-issue-directx-sdk-june-2010-setup-and-the-s1023-error.aspx
* The 32 bit MinGW-build (gcc 4.8.0, dwarf exception handing, posix threading) toolchain and unpack it on E:\
http://download.qt-project.org/development_releases/prebuilt/mingw_32/x32-4.8.0-release-posix-dwarf-rev2.7z
* ActivePerl, Python, Ruby - as described on http://qt-project.org/doc/qt-5/windows-requirements.html
* MSYS command prompt - as described on http://qt-project.org/wiki/Compiling-OpenSSL-with-MinGW

3) Compile OpenSSL (more detailed see on http://qt-project.org/wiki/Compiling-OpenSSL-with-MinGW) - sources are laid on E:\
* Open MSYS shell
* `cd /e`
* `tar zxvf openssl-1.0.1g.tar.gz`
* `cd openssl-1.0.1g`
* `export PATH=/e/mingw32/bin:$PATH`
* `./Configure --prefix=$PWD/dist no-idea no-mdc2 no-rc5 shared mingw`
* `make depend && make && make install`
* `cp dist/bin/*.dll dist/lib/`

4) Compile Qt - sources are laid in E:\5.2.1\
* open Windows command line - cmd.exe
* `e:`
* `set PATH=e:\mingw32\bin\;%PATH%`
* `set PATH=e:\qt_temp\qtbase\bin\;%PATH%`
* `set PATH=e:\5.2.1\gnuwin32\bin\;%PATH%`
* `set QMAKESPEC=win32-g++`
* `set PATH=e:\openssl-1.0.1g\dist\bin;%PATH%`
* `set INCLUDE=%INCLUDE%;e:\openssl-1.0.1g\dist\include`
* `set LIB=%LIB%;e:\openssl-1.0.1g\dist\lib`
* `mkdir qt_temp`
* `cd qt_temp`
* `..\5.2.1\configure.bat -prefix e:\qt_lib_openssl -platform win32-g++ -opensource -shared -debug-and-release -angle -openssl -nomake examples -nomake tests -no-compile-examples -qt-zlib`
* `mingw32-make`
* `mingw32-make install`

5) For check correct configure of Qt - see file e:\qt_temp\qtbase\config.summary It should contain:
* `Qt Configuration:`
* `...`
*     `angle`
*     `openssl`
* `...`
* `OpenSSL support.............yes`
* `...`
* `ZLIB support............qt`
* `...`
* `ANGLE...................yes`

6) If need Static build of Qt, You have to replace option **-shared -openssl** with **-release -static -openssl-linked** for configure.bat
When using static build for creating application, need fix linker options:
* In file e:\qt_lib_openssl\lib\Qt5Network.prl replace "-lssleay32 -llibeay32 -lcrypt32" with "-lssl -lcrypto -lcrypt32 -lgdi32"
* In application .pro file add
`QMAKE_LFLAGS += -static`

7) For increase speed of building, some modules may be skipped (add to options of configure.bat):

`-no-cups -skip qtconnectivity -skip qtwebkit -skip qtxmlpatterns -skip qtquickcontrols -skip qtquick1 -skip qtmultimedia -skip qtscript -skip qtdeclarative -skip qtwinextras -skip qtsensors -skip qttools -skip qtlocation -skip qtactiveqt`