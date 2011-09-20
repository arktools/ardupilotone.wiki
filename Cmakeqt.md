# Using CMake and Qt Creator to develop and deploy

## Windows

* Install QTCreator (http://get.qt.nokia.com/qtcreator/qt-creator-win-opensource-2.2.1.exe)
* Install Arduino-0022 (http://arduino.googlecode.com/files/arduino-0022.zip)
* Download CMake (http://www.cmake.org/files/v2.8/cmake-2.8.5-win32-x86.zip)
* Download Plink/Putty (http://the.earth.li/~sgtatham/putty/latest/x86/putty-0.61-installer.exe)

* Add Arduino-SDK rootpath to system path variable
* Add your <qtcreator-path>\mingw\bin to system path variable
* Add <cmake-path>\bin to system-path variable
* Add <putty/plink-path> to system-path variable

* Run QTCreator, Open CMakeLists.txt in base directory
* Run cmake with QTCreator - This MUST run through without errors
* Compile using QTCreator
* Set Comport in CMakeList.txt in ArduPilotOne source dir
* Go to qtcreator-build folder. Open commmand line and run "mingw32-make upload"
* Open command line and run "mingw32-make ardupilotone-serial" for the serial console

## Linux

