This page explain how to setup your build environment if you want to compile Webcamoid for Windows or Wine while working in GNU/Linux.

**NOTE:** These instructions are focused in Arch Linux since I did not found an equivalent setup for other distros.  

## Installing dependencies ##

Webcamoid uses Martchus' Qt packages for building binaries for Windows, you can find them in AUR or precompiled, [see here](https://github.com/Martchus/PKGBUILDs) for more information. [Here](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-mingw/install_deps.sh#L52) you can check all required dependencies.

Build and install from command line
===================================

You can build and install Webcamoid as follows:

```
mkdir webcamoid-build
cmake \
    -S webcamoid \
    -B webcamoid-build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX="${PWD}/webcamoid-bin" \
    -DQT_QMAKE_EXECUTABLE="/usr/${TARGET_ARCH}-w64-mingw32/lib/qt/bin/qmake" \
    -DCMAKE_C_COMPILER="${TARGET_ARCH}-w64-mingw32-gcc" \
    -DCMAKE_CXX_COMPILER="${TARGET_ARCH}-w64-mingw32-g++" 
make -C webcamoid-build -j4
make -C webcamoid-build install
```

Where **TARGET_ARCH** can be either **x86_64** or **i686**. You can also replace **gcc** and use **clang** instead.  
Also you can check CMake documentation [here](https://cmake.org/cmake/help/latest/manual/cmake.1.html) and [here](https://cmake.org/runningcmake/) if you have any doubt.

## Running Webcamoid in Wine ##

Create a _webcamoid.bat_ with the following contents:

```
set Path=%cd%\webcamoid-bin\bin;Z:\usr\%TARGET_ARCH%-w64-mingw32\bin;%Path%
webcamoid
```

**TARGET_ARCH** should be the same as before.  
And then run Webcamoid with:

```
wineconsole webcamoid.bat
```
