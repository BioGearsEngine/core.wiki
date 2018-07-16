These instructions depend on the following packages

1. wget
1. build-essential
1. g++
1. git
1. ninja-build
1. libncurses5-dev

```
  sudo apt-get install wget
  sudo apt-get install git
  sudo apt-get install ninja-build
  sudo apt-get install libncurses5-dev
  sudo apt-get install build-essential
  sudo apt-get install g++
  sudo apt-get install automake
```

*Installing CMake*
|Cmake 3.12| [source](https://cmake.org/files/v3.12/cmake-3.12.0-rc3.tar.gz) 

If you do not want to install CMake 3.12 as a global package remember to update your PATH variable to include the installation directory you choose.
```
cd ~
mkdir src
cd src
wget https://cmake.org/files/v3.12/cmake-3.12.0-rc3.tar.gz
tar -xf cmake-3.12.0*.tar.gz
cd cmake-3.12.0-rc3
./bootstrap --parallel=4 --prefix=/usr/local
make -j4
sudo install
```

*Building eigen*

From your home or development directory do the following
```
cd ~/src
wget http://bitbucket.org/eigen/eigen/get/3.3.4.tar.gz
tar -xf 3.3.4.tar.gz
cd eigen-eigen-5a0156e40feb
mkdir build ; cd build
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=/opt/biogears/external ..
ninja install
```

*Building log4cpp*

```
cd ~/src
wget https://github.com/StevenAWhite/log4cpp/archive/master.zip
unzip master.zip
cd log4cpp-master
mkdir build ; cd build
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=/opt/biogears/external -DCMAKE_BUILD_TYPE=Release ..
ninja install
```

*Building xerces-c*

```
cd ~/src
wget http://mirror.olnevhost.net/pub/apache//xerces/c/3/sources/xerces-c-3.2.1.tar.gz
tar -xf xerces-c-3.2.1.tar.gz
cd xerces-c-3.2.1
mkdir build ; cd build
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=/opt/biogears/external -DCMAKE_BUILD_TYPE=Release ..
ninja install
```

*installing xsd*

```
cd ~/src
wget https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd-4.0.0-x86_64-linux-gnu.tar.bz2
tar -xf xsd-4.0.0-x86_64-linux-gnu.tar.bz2
cd xsd-4.0.0-x86_64-linux-gnu
cp -r bin /opt/biogears/external
cp -r libxsd/xsd /opt/biogears/external/include/
```

__Building Biogears Core__

```
cd /opt/biogears/
git clone https://github.com/BioGearsEngine/core.git core
cd core
mkdir build; cd build
cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr -DCMAKE_PREFIX_PATH=/opt/biogears/external  -DARA_Biogears_BUILD_JAVATOOLS=OFF -DARA_Biogears_BUILD_HOWTOS=OFF ..
cmake --build . --config Release --target scenario_driver
```