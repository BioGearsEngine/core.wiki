## System Dependencies 
These instructions depend on  having completed the x86_64 dependency list. 

|package|
|----|
|build-essential|
|g++-aarch64-linux-gnu|

```
  sudo apt-get install g++-aarch64-linux-gnu
```
## Cross compiling in CMake
Cross compiling in CMake is fairly simple.  Most problems can be solved by making a short toolchain file which is handed to cmake on the first pass of configuration. If you forget this toolchain file you will need to delete the build directory and start from over.  The contents of our example toolchain file are below

aarch64-linux-gnu-gcc-7
```
# the name of the target operating system
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_GENERATOR "GNU Makefiles")
set(CMAKE_SYSTEM_PROCESSOR "armv8-a")
# which compilers to use for C and C++
set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc-7)
set(CMAKE_C_FLAGS "-march=armv8-a+simd  --std=c11 -fPIC")
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++-7)
set(CMAKE_CXX_FLAGS "-march=armv8-a+simd  --std=c++14 -fPIC")

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

```

Based on your aarch64 target you may need to modify the march flags. Toolchains files are very specific to your exact development board, sysroot, and cross compilers. Feel free to adjust yours accordingly.  This example targets a ARMv8-A bord like a Cortex-A57

for all examples bellow  we will assume you have named your toolchain file aarch64-linux-gnu-gcc-7 and placed in in /opt/biogears/toolchains/.  You can however place this file anywhere you want named anything you prefer, you will simply need to adjust your cmake commands accordingly.

## External Libraries
Each entry in this list is written as though you are starting from your home directory or a common development folder. for instance /opt/biogears/sources/

*Building eigen*

```
cd ~/src/
wget http://bitbucket.org/eigen/eigen/get/3.3.4.tar.gz
tar -xf 3.3.4.tar.gz
cd eigen-eigen-5a0156e40feb
mkdir build-aarch64 ; cd build-aarch64
cmake -G Ninja -DCMAKE_TOOLCHAIN_FILE=/opt/biogears/toolchains/aarch64-linux-gnu-gcc-7 \
               -DCMAKE_INSTALL_PREFIX=/opt/biogears/external_aarch64 \
                ..
ninja install
```

*Building log4cpp*

```
cd ~/src/
wget https://github.com/StevenAWhite/log4cpp/archive/master.zip
unzip master.zip
cd log4cpp-master
mkdir build-aarch64 ; cd build-aarch64
cmake -G Ninja -DCMAKE_TOOLCHAIN_FILE=/opt/biogears/toolchains/aarch64-linux-gnu-gcc-7 \
               -DCMAKE_INSTALL_PREFIX=/opt/biogears/external_aarch64 \
               -DCMAKE_BUILD_TYPE=Release \
               ..
ninja install
```

*Building xerces-c*

```
cd ~/src/
wget http://mirror.olnevhost.net/pub/apache//xerces/c/3/sources/xerces-c-3.2.1.tar.gz
tar -xf xerces-c-3.2.1.tar.gz
cd xerces-c-3.2.1
mkdir build-aarch64 ; cd build-aarch64
cmake -G Ninja -DCMAKE_TOOLCHAIN_FILE=/opt/biogears/toolchains/aarch64-linux-gnu-gcc-7 \
               -DCMAKE_INSTALL_PREFIX=/opt/biogears/external_aarch64 \
               -DCMAKE_BUILD_TYPE=Release \
               ..
ninja install
```

*installing xsd*
For XSD we need a xsd binary we can run on our host system and header files we can use on our target platform. 
For this reason you will install the bin dir of the xsd 4.0 build in /opt/biogears/external not /opt/biogears/external_aarch64. While the includes will go in the latter.
```
cd ~/src/
wget https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd-4.0.0-x86_64-linux-gnu.tar.bz2
tar -xf xsd-4.0.0-x86_64-linux-nu.tar.bz2
cd xsd-4.0.0-x86_64-linux-gnu
cp -r bin /opt/biogears/external
cp -r libxsd/xsd /opt/biogears/external_aarch64/include/
```

__Building Biogears Core__

Cross Compiling Biogears is only slightly different then compiling biogears natively.
Two variables control where CMake will search for deps. IN our guide for compiling natively to ubuntu 18.04 we assumed you installed your deps /opt/biogears/external so we will assume this is also where the xsd compiler is located for this build.

| Variable | Purpose|
|---------|--------|
| CMAKE_PREFIX_PATH | Search for programs that can run on the host machine
| CMAKE_FIND_ROOT_PATH | Search for libraries and headers for the target machine |

both variables can accept a simi-colon delimited list of locations so if you have a sysroot you need to reference for cross compilation add it to CMAKE_FIND_ROOT_PATH or if you have other host executables to find add those paths to CMAKE_PREFIX_PATH

```
cd /opt/biogears/
git clone https://github.com/BioGearsEngine/core.git core
cd core
mkdir build-aarch64; cd build-aarch64
cmake -G "Ninja" -DCMAKE_TOOLCHAIN_FILE=/opt/biogears/toolchains/aarch64-linux-gnu-gcc-7 \
               -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr \
               -DCMAKE_PREFIX_PATH=/opt/biogears/external \
               -DCMAKE_FIND_ROOT_PATH =/opt/biogears/external_aarch64 \
               -DARA_Biogears_BUILD_JAVATOOLS=OFF \
               -DARA_Biogears_BUILD_HOWTOS=OFF \
               ..
cmake --build . --config Release --target scenario_driver
```