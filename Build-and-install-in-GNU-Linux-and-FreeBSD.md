Please, read the [raw build guide](https://github.com/webcamoid/webcamoid/wiki/Raw-build-and-install) and [deploy guide](https://github.com/webcamoid/webcamoid/wiki/Deploy-and-create-self-contained-binary-packages) before reading this guide, there you will find all available configurations to tweak the build.  

Installing dependencies
=======================

Dependencies for software development in GNU/Linux can be really hard to manage and keep updated, specially because there is no a standard way of installing a package. So to keep in sync with project development, this guide will just provide you a link to where you can find the dependencies required to build Webcamoid:

- **Arch**: [check this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-arch/install_deps.sh#L91)  
- **Debian/Ubuntu**: [check this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-debian/install_deps.sh#L96) and [this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-ubuntu/install_deps.sh#L105)  
- **Fedora**: [check this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-fedora/install_deps.sh#L82)  
- **Mageia**: [check this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-mageia/install_deps.sh#L83)  
- **OpenSUSE**: [check this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/linux-opensuse/install_deps.sh#L91)  
- **FreeBSD**: [check this](https://github.com/webcamoid/webcamoid/blob/8cede577b78b8c4ef90bfbc0a4053dea13875ac4/ports/ci/cirrus/install_deps.sh#L22)

Build and install from command line
===================================

You can build and install Webcamoid as follows:

```
mkdir webcamoid-build
cmake \
    -S webcamoid \
    -B webcamoid-build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr
cmake --build webcamoid-build --parallel 4
sudo cmake --install webcamoid-build
```

Also you can check CMake documentation [here](https://cmake.org/cmake/help/latest/manual/cmake.1.html) and [here](https://cmake.org/runningcmake/) if you have any doubt.

Build from an IDE
==================

You can build and develop Webcamoid using any IDE supporting CMake, you can check the links for available IDEs [here](https://en.wikipedia.org/wiki/CMake) and [here](https://en.wikipedia.org/wiki/Comparison_of_integrated_development_environments#C/C++).
