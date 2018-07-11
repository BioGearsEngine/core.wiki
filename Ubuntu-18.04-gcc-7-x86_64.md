
These instructions depend on the following packages
|package|
|----|
|build-essential|
|g++|
|git|
|ninja-build|
|libncurses5-dev|

```
  sudo apt-get install git
  sudo apt-get install ninja-build
```

*Installing CMake*
|Cmake 3.12| [source](https://cmake.org/files/v3.12/cmake-3.12.0-rc3.tar.gz) 

If you do not want to install CMake 3.12 as a global package remember to update your PATH variable to include the installation directory you choose.
```
cd ~
mkdir src
cd src
wget https://cmake.org/files/v3.12/cmake-3.12.0-rc3.tar.gz
tar -xf cmake-3.12.0*.tgz
cd cmake-3.12.0-rc3
./bootstrap --parallel 4 --prefix=/usr/local
make -j4
```