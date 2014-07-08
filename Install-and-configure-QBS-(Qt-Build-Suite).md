# Documentation
* http://qt-project.org/wiki/QBS
* http://qt-project.org/doc/qbs-1.2/index.html

# Install
1. Download Qt5.3.0 + QBS1.2.2 ([http://download.qt-project.org/official_releases/qbs/](http://download.qt-project.org/official_releases/qbs/))
2. Unpack qbs-1.2.2.zip in any folder.
3. Make Windows global system environment variable **QBS** with value "d:\install\qbs\qbs-1.2.2\bin" and add it to **PATH** Details on [http://www.computerhope.com/issues/ch000549.htm](http://www.computerhope.com/issues/ch000549.htm)
4. Install Qt5.3.0
5. Fix QBS build in QtCreator: In file C:\Qt\Qt5.3.0\Tools\QtCreator\share\qtcreator\qbs\share\qbs\modules\cpp\GenericGCC.qbs add line `import "windows.js" as Windows` to "import" section
6. Enable QBS in QtCreator: Open window "Help/About Modules", check module QbsProjectManager, restart QtCreator

# Configure
1. Add documentation in QtCreator: d:\install\qbs\qbs-1.2.2\doc\qbs.qch

For compile on windows, need build QBS (http://qt-project.org/wiki/qbs)
QBS must be build by compiler, which was used for compile Qt Framework.
Sources prefer get from stable snapshots: http://download.qt-project.org/official_releases/qbs/

For build Notikeys from command line on Windows, it's neccessery to add Qt and toolchain in %PATH%:
set PATH=e:\Qt_own\Qt5.3.0\5.3\mingw482_32\bin;%PATH%
set PATH=e:\Qt_own\Qt5.3.0\Tools\mingw482_32\bin;%PATH%
qbs install --install-root build

And run:
build\gui.exe

When build from QtCreator, all necessary files will be stored in folder "install-root" (in temporary build folder)