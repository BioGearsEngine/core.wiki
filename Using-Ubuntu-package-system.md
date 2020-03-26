These instructions depend on the following packages

**packages**
1. wget
1. build-essential
1. g++
1. git
1. ninja-build
1. libncurses5-dev
1. libeigen3-dev
1. liblog4cpp5-dev
1. libxerces-c-dev


```
  sudo apt-get install wget
  sudo apt-get install git
  sudo apt-get install ninja-build
  sudo apt-get install libncurses5-dev
  sudo apt-get install build-essential
  sudo apt-get install g++
  sudo apt-get install automake
  sudo apt-get install libeigen3-dev
  sudo apt-get install liblog4cpp5-dev
  sudo apt-get install libxerces-c-dev
```

*Installing CMake*

* Cmake 3.16 -- [source](https://github.com/Kitware/CMake/releases/download/v3.16.5/cmake-3.16.5.tar.gz) 

If you do not want to install CMake 3.16 as a global package remember to update your PATH variable to include the installation directory you choose.
```
cd ~
mkdir src
cd src
wget https://github.com/Kitware/CMake/releases/download/v3.16.5/cmake-3.16.5.tar.gz
tar -xf cmake-3.16.*.tar.gz
cd cmake-3.16.5
./bootstrap --parallel=4 --prefix=/usr/local
make -j4
sudo make install
```

*installing eigen*

  ```sudo apt-get install libeigen3-dev```

*installing log4cpp*

  ```sudo apt-get install liblog4cpp5-dev```

*installing xerces-c*

  ```sudo apt-get install libxerces-c-dev```

*installing xsd*
```
wget https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd_4.0.0-1_amd64.deb
sudo dpkg -i xsd_4.0.0-1_amd64.deb
```

*installing SSL*
```
sudo apt-get install libssl-dev
```
Note that this step can be avoided if you instead uncheck the CMake setting *MZ_OPENSSL*.

__Building Biogears Core__

```
cd /opt/biogears/
git clone https://github.com/BioGearsEngine/core.git core
cd core
mkdir build; cd build
cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr \
                 -DBiogears_BUILD_JAVATOOLS=OFF \
                 -DBiogears_BUILD_HOWTOS=OFF \
                 ..

ninja scenario_driver
```