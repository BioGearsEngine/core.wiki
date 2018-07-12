## System Dependencies 
These instructions depend on  having completed the x86_64 dependency list. 

|package|
|----|
|build-essential|
|g++-aarch64-linux-gnu|

```
  sudo apt-get install g++-aarch64-linux-gnu
```

## External Libraries
Each entry in this list is written as though you are starting from your home directory or a common development folder. for instance /opt/biogears/sources/

*Building eigen*


```
wget http://bitbucket.org/eigen/eigen/get/3.3.4.tar.gz
tar -xf 3.3.4.tar.gz
cd eigen-eigen-5a0156e40feb
mkdir build-aarch64 ; cd build-aarch64
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=/opt/biogears/external_aarch64 ..
ninja install
```

*Building log4cpp*

```
wget https://github.com/StevenAWhite/log4cpp/archive/master.zip
unzip master.zip
cd log4cpp-master
mkdir build-aarch64 ; cd build-aarch64
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=/opt/biogears/external_aarch64 -DCMAKE_BUILD_TYPE=Release ..
ninja install
```

*Building xerces-c*

```
wget http://mirror.olnevhost.net/pub/apache//xerces/c/3/sources/xerces-c-3.2.1.tar.gz
tar -xf xerces-c-3.2.1.tar.gz
cd xerces-c-3.2.1
mkdir build-aarch64 ; cd build-aarch64
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=/opt/biogears/external_aarch64 -DCMAKE_BUILD_TYPE=Release ..
ninja install
```

*installing xsd*

```
wget https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd-4.0.0-x86_64-linux-gnu.tar.bz2
tar -xf xsd-4.0.0-x86_64-linux-nu.tar.bz2
cp -r bin /opt/biogears/external_aarch64
cp -r libxsd/xsd /opt/biogears/external_aarch64/include/
```

__Building Biogears Core__

```
cd /opt/biogears/
git clone https://github.com/BioGearsEngine/core.git core
cd core
mkdir build-aarch64; cd build-aarch64
cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr -DCMAKE_PREFIX_PATH=/opt/biogears/external_aarch64  -DARA_Biogears_BUILD_JAVATOOLS=OFF -DARA_Biogears_BUILD_HOWTOS=OFF ..
cmake --build . --config Release --target scenario_driver
```