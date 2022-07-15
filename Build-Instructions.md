## Building BioGears

The following is a guide for building BioGears for a few target platform.  It is used as a guide. of our new build-system.

### Dependencies 
BioGears requires the following libraries to compile.  The specific versions listed are used in our internal CI chain and will work easily with CMakes package system, but older versions are compatible with manual CMake configuration. Newer releases will generally include bug fixes and be compatible with BioGears unless API changes have occurred. If an incompatible version of a dependency is known we will document the issue until a fix is resolved. 

| Project | Version  | Release Date  | URL  |
|---|---|---|---|
|cmake| 3.19 | January 28, 2020 | [win](https://github.com/Kitware/CMake/releases/download/v3.19.4/cmake-3.19.4-win64-x64.msi) [linux](https://github.com/Kitware/CMake/releases/download/v3.19.4/cmake-3.19.4-Linux-x86_64.tar.gz) [macos](https://github.com/Kitware/CMake/releases/download/v3.19.4/cmake-3.19.4-macos10.10-universal.dmg)
|  eigen | 3.3.4  |  2017-12-29 | [zip](https://gitlab.com/libeigen/eigen/-/archive/3.3.4/eigen-3.3.4.zip) [tar.gz](https://gitlab.com/libeigen/eigen/-/archive/3.3.4/eigen-3.3.4.tar.gz)  |
|  xerces-c |   3.2.3 | 2018-09-19 | [Build Instructions](https://xerces.apache.org/xerces-c/build-3.html)  |
|  xsd | 4.0  |  2014-07-22 | [zip](https://www.codesynthesis.com/download/xsd/4.0/windows/i686/xsd-4.0.0-i686-windows.zip) [tar.gz](https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd-4.0.0-x86_64-linux-gnu.tar.bz2)  |
|dirent.h  | [toronkko/dirent](https://github.com/tronkko/dirent/) | | [zip](https://github.com/StevenAWhite/dirent/archive/master.zip)

### Platforms
Biogears is tested on the following platforms.
    windows-vc17-md-x64
    windows-vc16-md-x64
    linux-gcc-core2_64
    linux-gcc-aarch64
    macos-llvm-yosemite

### Using CMake
| Variable | Purpose  | Example |
|---|---|---|
|CMAKE_ROOT_FIND_PATH | Search Path for Cross Patform Purposes | /opt/aarch64-sysroot/ |
|CMAKE_PREFIX_PATH | Search path for CMake packages | /opt/xerces-c;/opt/xsd|
|CMAKE_INSTALL_PREFIX| Destination of Biogears libraries | C:/Biogears |
|Biogears_BUILD_JAVATOOLS| Toogle building Java Tools (Deprecated) | ON/OFF |
|Biogears_BUILD_HOWTOS| Toggle the building of SDK Examples | ON/OFF |

It should be noted that the backslash '/' character is often used as an escape character in most shells. For this reason CMake prefers to receive all paths even on windows with foward-slashes '/'  In these examples all paths are written as backslashes, but you may want to write them with fowardslashes to avoid any complications.

# System Requirements
Biogears is a fairly large code base. We are always working on ways to optimize the code both in terms of performance and compilation time, but just by the nature of the beast you should use a very modern machine to compile it.  Using parallel compilation of 8 cores compilation can be as low as ten minutes, but compilation with a single core can take hours.  Additionally, the codebase encourages function interlining which can require a great deal of memory to process. Parallel builds using GCC Regularlly require near 8GB of ram so be prepared. We suggest the following minimum requirements. 

<table>
<tr><th>Part</th><th>Suggestion</th></tr>
<tr><th colspan=2 align="center" >Building Specs</th></tr>
<tr><td>CPU</td><td>Intel i7 or Ryzen 5</td></tr>
<tr><td>Memory</td><td>8GBs</td></tr>
<tr><td>Disk Space</td><td>2GBs</td></tr>
<tr><th colspan=2 align="center">Running Specs</th></tr>
<tr><td>CPU</td><td>Intel i3 or Ryzen 3</td></tr>
<tr><td>Memory</td><td> 10 MBs</td></tr>
<tr><td>Disk Space</td><td>10GBs</td></tr>
</table>

## Windows
* ### [[Compiling on Visual Studio 2019 Win64]]
* ### [[Compiling on Visual Studio 2022 Win64]]

## Linux
This section will cover building Biogears for AMD64 architectures and cross compiling to arm variants. 

* ### [[Compiling on Ubuntu 20.04 gcc-9 x86_64]]
* ### [[Compiling on Ubuntu 20.04 gcc-9 aarch64 ]]
* ### [[Compiling on Ubuntu 20.04 gcc-9 armhf]]

## MacOS 
This section will cover building BioGears on MacOS using Xcode and brew package manager

* ### [[Compiling on MacOS 10.13 llvm 9.1 x86_64-apple-darwin17]]

## Android
This section covers building BioGears for Android on various systems

* ### [[ Cross Compiling BioGears for Android ]]

## IOS 
This section covers building BioGears for IOS with a focus on Unity Integration

* ### [[ Cross Compiling BioGears for iOS ]]