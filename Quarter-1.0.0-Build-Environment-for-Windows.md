This page describes how to build version 1.1.0 of the Quarter GUI for Coin 3D. These instructions use the new CMake build environment. Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Dependencies](#dependencies)
* [Download the Source](#download-the-source)
* [Quarter Build Instructions](#quarter-build-instructions)
  * [Run CMake](#run-cmake)
    * [Qt5 Configuration](#qt5-configuration)
    * [Qt6 Configuration](#qt6-configuration)
  * [Build Quarter](#build-quarter)
  * [Install Quarter](#install-quarter)

# Dependencies

Quarter has the following dependencies:
* Qt 5.15.x, or Qt 6.x.x
* CMake 3.10.2
* Coin v4.0.x

# Download the Source

The Coin 3D Quarter source code resides on Github (https://github.com/magic-lantern-studio/quarter). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules https://github.com/magic-lantern-studio/quarter quarter
````

This will create the _quarter_ directory and set the branch to _master_.

Note that the master branch contains the source from the original Coin3D Quarter v1.1.0 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern

# Quarter Build Instructions

These instructions focus on building the Quarter GUI library using CMake. The instructions are geared towards an Windows 10 host development platform.

## Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

### Qt5 Configuration

To use the Qt5 SDK, do the following:

````
cmake -Hquarter -Bquarter_build -G "Visual Studio 15 2017" -A x64 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH="C:\Coin3D;C:\Qt\5.15.0\msvc2017_64" -DQUARTER_USE_QT5=TRUE -DQUARTER_BUILD_DOCUMENTATION=OFF
````

This will create a **quarter_build** directory containing the build Makefile hierarchy. Qt 5.x.x will be used; make sure that _qmake_ is in your **PATH** environment variable so that cmake can find the version of Qt5 that you want to use (i.e. 'export PATH=$HOME/Qt/5.15.0/gcc_64/bin:$PATH').

>[!Note]
> If you are using the Qt installation instructions found on [Qt5.x Build Environment on Windows](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-Windows#qt-515-documentation),
> then you will need to modify the CMAKE_PREFIX_PATH to "-DCMAKE_PREFIX_PATH="C:\Coin3D;C:\Qt\Qt-5.15.14\qtbase".

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.

>[!Note]
> To make a version that uses _QOpenGLWidget_ instead of _QGLWidget_, use the _qopenglwidget-port_ branch and define **-DQUARTER_USE_QOPENGLWIDGET=TRUE**.

### Qt6 Configuration

To use the Qt6 SDK, do the following:

````
cmake -Hquarter -Bquarter_build -G "Visual Studio 15 2017" -A x64 -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH="C:\Coin3D;C:\Qt\5.15.0\msvc2017_64" -DQUARTER_USE_QT6=TRUE -DQUARTER_BUILD_DOCUMENTATION=OFF
````
This will create a **quarter_build** directory containing the build Makefile hierarchy. Qt 6.x.x will be used; make sure that _qmake_ is in your **PATH** environment variable so that cmake can find the version of Qt6 that you want to use (i.e. 'export PATH=$HOME/Qt/6.5.1/gcc_64/bin:$PATH').

>[!Note]
> Qt6 will use the _QOpenGLWidget_ by default. The _master_ branch should work fine without additional configuration.

## Build Quarter

Build the Quarter library, **quarter.dll**:

````
cmake --build quarter_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
````

## Install Quarter

To install the library, header files and documentation, do the following:

````
cmake --build quarter_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
````

The library will be installed in C:\Coin3D\lib\quarter.dll. The header files will be installed in the C:\Coin3D\include directory. HTML pages are populated in the ??? directory. The manual pages are installed into ???.