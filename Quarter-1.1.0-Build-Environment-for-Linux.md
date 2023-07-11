This page describes how to build version 1.1.0 of the Quarter GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

> ℹ️ **_Note:_** These instructions work for both the Linux and MacOS platforms.

## Table of Contents
* [Dependencies](#dependencies)
* [Download the Source](#download-the-source)
* [Quarter Build Instructions](#quarter-build-instructions)
  * [Run CMake](#run-cmake)
  * [Build Quarter](#build-quarter)
  * [Install Quarter](#install-quarter)

# Dependencies

Quarter has the following dependencies:
* Qt 5.15.0
* CMake 3.10.2

# Download the Source

The Coin 3D Quarter source code resides on Github (https://github.com/magic-lantern-studio/quarter). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules https://github.com/magic-lantern-studio/quarter quarter
````

This will create the _quarter_ directory and set the branch to _master_.

Note that the master branch contains the source from the original Coin3D Quarter v1.1.0 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern

# Quarter Build Instructions

These instructions focus on building the Quarter GUI library using CMake. The instructions are geared towards an Ubuntu 18.04 LTS host development platform.

## Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

````
cmake -Hquarter -Bquarter_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PREFIX_PATH="/usr/local" -DQUARTER_USE_QT5=TRUE -DQUARTER_BUILD_DOCUMENTATION=OFF
````

This will create a **quarter_build** directory containing the build Makefile hierarchy. Qt 5.x.x will be used; make sure that _qmake_ is in your **PATH** environment variable so that cmake can find the version of Qt5 that you want to use (i.e. 'export PATH=$HOME/Qt/5.15.0/gcc_64/bin:$PATH').

> :information_source: **_Note_**: To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.

> :information_source: **_Note_**: To make a version that uses _QOpenGLWidget_ instead of _QGLWidget_, use the _qopenglwidget-port_ branch and define **-DQUARTER_USE_QOPENGLWIDGET=TRUE**.

## Build Quarter

Build the Quarter library, **libQuarter.so**:

````
cd quarter_build
make
````

## Install Quarter

To install the library, header files and documentation, do the following:

````
make install
````

The library will be installed in _/usr/local/lib/libQuarter.so_. The header files will be installed in the _/usr/local/include_ directory. HTML pages are populated in the _/usr/local/share/doc/quarter/html_ directory. The manual pages are installed into _/usr/local/man_.