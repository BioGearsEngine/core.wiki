## Installing Brew and Dependencies


Instructions on this can be found elsewhere. To get started copy and paste the following into your terminal: 

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

```

Now make sure you link the /usr/local/opt folder in your .bash_profile (Note this linking may happen automatically when you install brew). Once properly linked install the following packages: 

```
  brew install wget
  brew install git
  brew install ninja
  brew  install g++
  brew  install gcc
  brew  install eigen
  brew  install log4cpp
  brew  install xerces-c
```
### Installing Code synthesis xsd: 
download prebuild libraries (you might need to accept a self signed certificate here. If that is the case just run the same command with the --no-check-certificate flag at the end of the wget command) and unzip:

```
cd ~/
mkdir biogearsExternal
cd biogearsExternal
wget https://www.codesynthesis.com/download/xsd/4.0/macosx/i686/xsd-4.0.0-i686-macosx.tar.bz2
tar -jxvf archive_name.tar.bz2
```

Then append your .bash_profile to include ~/xsd-4.0.0-i686-macos/bin


### Installing CMake
We will assume that you install cmake through the image provided: 

* Cmake 3.16 -- [package](https://github.com/Kitware/CMake/releases/download/v3.16.5/cmake-3.16.5-Darwin-x86_64.dmg) 

This will also install the GUI (will help with compilation and debuging)

You can also install through brew: 

```
  brew install cmake
```

## Building BioGears
For this installation I will assume that you are working in ~/Desktop/biogears directory

First confirm your username by using typing `whoami`

In the following examples replace `<USER>` with the output of `whoami`
```
cd ~/Desktop/biogears
git clone https://github.com/BioGearsEngine/core.git core
cd core
mkdir build; cd build
cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr \
                 -DCMAKE_PREFIX_PREFIX_PATH='/usr/local/opt;/home/<USER>/biogearsExternal/xsd-4.0.0-i686-macosx'
                 -DBiogears_BUILD_JAVATOOLS=OFF \ 
                 -DBiogears_BUILD_HOWTOS=OFF \
                 ..

ninja scenario_driver