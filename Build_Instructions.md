## Building Biogears

The following is a guide for building biogears for a few target platform.  It is used as a guide. of our new buildsystem.

### Dependeincies 
Biogears requires the following libraries to compile.  The specific versions listed are used in our internal CI chain and will work easily with CMAKEs package system, but older versions are compatible with manual CMake configuration.

| Project | Version  | Release Date  | URL  |
|---|---|---|---|
|  eigen | 3.3.4  |  2017-12-29 | [zip](http://bitbucket.org/eigen/eigen/get/3.3.4.zip) [tar.gz](http://bitbucket.org/eigen/eigen/get/3.3.4.tar.gz)  |
|  log4cpp | 1.1.3  |  2016-08-02 | [tar.gz](https://sourceforge.net/projects/log4cpp/files/log4cpp-1.1.x%20%28new%29/log4cpp-1.1/log4cpp-1.1.3.tar.gz/download)  |
|  xerces-c |   3.2.1 | 2010-04-21 | [zip](http://mirror.olnevhost.net/pub/apache//xerces/c/3/sources/xerces-c-3.2.1.zip) [tar.gz](http://mirror.olnevhost.net/pub/apache//xerces/c/3/sources/xerces-c-3.2.1.tar.gz)  |
|  xsd | 4.0  |  2014-07-22 | [zip](https://www.codesynthesis.com/download/xsd/4.0/windows/i686/xsd-4.0.0-i686-windows.zip) [tar.gz](https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd-4.0.0-x86_64-linux-gnu.tar.bz2)  |
|dirent.h  | [toronkko/dirent](https://github.com/tronkko/dirent/) | | [source](https://raw.githubusercontent.com/tronkko/dirent/master/include/dirent.h)

### Platforms
Biogears is tested on the following platforms.

    windows-vc15-md-x64
    linux-gcc-core2_64
    linux-gcc-aarch64
    macos-llvm-yosemite

### Using CMake
| Variable | Purpose  | Example |
|---|---|---|
|CMAKE_ROOT_FIND_PATH | Search Path for Cross Patform Purposes | /opt/aarch64-sysroot/ |
|CMAKE_PREFIX_PATH | Search path for CMake packages | /opt/xerces-c;/opt/xsd;/opt/log4cpp;/opt/xsd |
|CMAKE_INSTALL_PREFIX| Destination of Biogears libraries | C:\Biogears |
|ARA_Biogears_BUILD_JAVATOOLS| Toogle building Java Tools| ON/OFF |
|ARA_Biogears_BUILD_HOWTOS| Toggle the building of SDK Examples | ON/OFF |

It should be noted that the backslash '\' character is often used as an escape character in most shells. For this reason CMake prefers to receive all paths even on windows with foward-slashes '/'  In these examples all paths are written as backslashes, but you may want to write them with fowardslashes to avoid any complications.
## Windows

### Visual Studio 2017 Win64
Building on Windows requires installation of the following packages

| Package | URL  |
|---|---|
|Visual Studio 2017| [Community](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=15) 
|CMake 3.12| https://cmake.org/files/v3.12/cmake-3.12.0-rc3-win64-x64.msi|

*Installing Visual Studio*

When installing visual studio select expert installation and install cpp and cli support. Instructions from micrsofot can be found [here](https://docs.microsoft.com/en-us/cpp/build/vscpp-step-0-installation)

*Installing CMake*

Once Visual Studio is installed simply run the MSI installer for CMake 3.11 or higher and select the INSTALL CMAKE in System Path to ensure it can be run from the command line.

**Building Dependecies**

It is suggested to gather all your deps in a UNIX style sysroot creating a biogears toolchain.  For these examples we will assume D:\development\biogears\external is the target location for this toolchain.

*Building eigen*

Eigen uses CMake as a build system and is a header only library so installation is very straight foward. If you haven't built Eigen before bewarned it comes with a large test suite which can take some time in configuration.  I suggest setting BUILD_TESTING=OFF before running CMake for the first time, however this can sometimes cause issues in the configuraiton step. If it does simple enable testing on the first run and disable on a second pass.  

| Variable | Value  | Note
|---|---|---|
|BUILD_TESTING|OFF| Disables all Eigen unit test |
|EIGEN_TEST_NOQT|ON| Disables testing Eigen using a QT Harness"
|CMAKE_INSTALL_PREFIX|D:\development\biogears\external|  Destination of libs after installation|

Open a  *x64 Native Tools Command Prompt* browse to your eigen source code to enter the following prompt line by line
```
  cd <Eigen Source Code>
  mkdir build
  cd build
  cmake .. -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=C:\biogears\external
  cmake .. -G "Visual Studio 15 2017 Win64" -DBUILD_TESTING=OFF -DEIGEN_TEST_NOQT=ON 
  cmake --build . --config Release 
  cmake --build . --config Release --target install
```  
*Building log4cpp*

Log4CPP is also a cmake project. So it is simple to build and configure. 

| Variable | Value  | Note
|---|---|---|
| CMAKE_DEBUG_POSTFIX | _d | String to append to debug variant of any log |
|CMAKE_INSTALL_PREFIX|D:\development\biogears\external|  Destination of libs after installation|

```
  cd <Source Code>
  mkdir build
  cd build
  cmake .. -G "Visual Studio 15 2017 Win64" -DCMAKE_DEBUG_POSTFIX=_d -DCMAKE_INSTALL_PREFIX=D:\development\biogears\external
  cmake --build . --config Release 
  cmake --build . --config Release --target install
  cmake --build . --config Debug 
  cmake --build . --config Debug --target install
```  
*Building xerces-c*

Also a CMake project fairly easy to build.

| Variable | Value  | Note
|---|---|---|
| CMAKE_DEBUG_POSTFIX | _d | String to append to debug variant of any log |
|CMAKE_INSTALL_PREFIX|D:\development\biogears\external|  Destination of libs after installation|

```
  cd <Source Code>
  mkdir build
  cd build
  cmake .. -G "Visual Studio 15 2017 Win64" -DCMAKE_DEBUG_POSTFIX=_d -DCMAKE_INSTALL_PREFIX=D:\development\biogears\external
  cmake --build . --config Release 
  cmake --build . --config Release --target install
  cmake --build . --config Debug 
  cmake --build . --config Debug --target install
```  
*Installing dirent.h*

For legacy purposes Biogears depends on dirent.h a non portable system header.  A port is available for Windows on github.  Until this requirement is removed in a future effort please place this header with in the INCLUDE_PATH of your build tools. In these examples you would simply download the [source](https://raw.githubusercontent.com/tronkko/dirent/master/include/dirent.h) to D:\development\biogears\external

*Installing XSD*

XSD is shipped as compiled binaries. Biogears requires a working xsd compiler for your host platform and the xsd header folder. Simply unarchive the zip file referenced in the dep section and copy and paste its contents to your sysroot or some other folder for referenc in the next step.

*Dirent.h*


**Building Biogears Core**
Biogears is a source based distribution.  You can pull it from [github](https://github.com/biogearsengine/core). Assuming you want to store your source tree in D:\development\biogears

```
D:
cd D:\development\biogears
git clone https://github.com/BioGearsEngine/core.git .
mkdir build
cmake -G "Visual Studio 15 2017 Win64" -DCMAKE_ROOT_PATH=D:\development\biogears\external -DARA_Biogears_BUILD_JAVATOOLS=OFF -DARA_Biogears_BUILD_HOWTOS=OFF ..
```

**Using Biogears Core Scenario Driver**
Pull the code from [github](https://github.com/BioGearsEngine/core.git).   
```
cd D:\deveopment\biogears\
git clone https://github.com/BioGearsEngine/core.git core
cd core
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=D:\biogears\usr -DCMAKE_PREFIX_PATH=D:\biogears\external  -DARA_Biogears_BUILD_JAVATOOLS=OFF -DARA_Biogears_BUILD_HOWTOS=OFF ..
cmake --build . --config Release --target scenario_driver
```
## Linux
This section will cover building Biogears for AMD64 architectures and cross compiling to arm variants. 

### [[Ubuntu 18.04 gcc-7 x86_64]]

