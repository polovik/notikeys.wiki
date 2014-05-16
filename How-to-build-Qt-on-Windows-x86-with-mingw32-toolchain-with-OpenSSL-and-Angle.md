This tutorial describes, how to build: Qt 5.2.1 with OpenSSL 1.0.1g and with Angle.

1. Download sources:
* from http://qt-project.org/downloads - Qt sources
* from http://www.openssl.org/source/ - openssl-1.0.1g.tar.gz
2. Download and install dependencies:
* DirectX SDK DXSDK_Jun10.exe
http://www.microsoft.com/en-us/download/details.aspx?id=6812
If VisualStudio with SP1 was previously installed, need unnistall it: http://blogs.msdn.com/b/chuckw/archive/2011/12/09/known-issue-directx-sdk-june-2010-setup-and-the-s1023-error.aspx
* The 32 bit MinGW-build (gcc 4.8.0, dwarf exception handing, posix threading) toolchain
http://download.qt-project.org/development_releases/prebuilt/mingw_32/x32-4.8.0-release-posix-dwarf-rev2.7z
* ActivePerl, Python, Ruby - as described on http://qt-project.org/doc/qt-5/windows-requirements.html
* MSYS command prompt - as described on http://qt-project.org/wiki/Compiling-OpenSSL-with-MinGW

