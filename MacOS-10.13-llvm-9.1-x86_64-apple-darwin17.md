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
### Installing CMake
We will assume that you install cmake through the image provided: 

* Cmake 3.12 -- [package](https://cmake.org/files/v3.12/cmake-3.12.0-Darwin-x86_64.dmg) 

This will also install the GUI (will help with compilation and debuging)

## Building BioGears