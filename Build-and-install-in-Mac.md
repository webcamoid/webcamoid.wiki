Please, read the [raw build guide](https://github.com/webcamoid/webcamoid/wiki/Raw-build-and-install) and [deploy guide](https://github.com/webcamoid/webcamoid/wiki/Deploy-and-create-self-contained-binary-packages) before reading this guide, there you will find all available configurations to tweak the build.  

## Installing dependencies

For building and developing Webcamoid in Mac, you need to install Homebrew, go to [Homebrew](https://brew.sh/) website and follow their install instructions, then  install the required [dependencies](https://github.com/webcamoid/webcamoid/blob/581d1d6506a47b421872e199610a54f833a8f568/ports/ci/mac/install_deps.sh#L32).

## Building Webcamoid

```
export PATH="/usr/local/opt/qt@5/bin:$PATH"
export LDFLAGS="$LDFLAGS -L/usr/local/opt/qt@5/lib"
export CPPFLAGS="$CPPFLAGS -I/usr/local/opt/qt@5/include"
export PKG_CONFIG_PATH="/usr/local/opt/qt@5/lib/pkgconfig:$PKG_CONFIG_PATH"

mkdir -p webcamoid-build
cmake \
    -S webcamoid \
    -B webcamoid-build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX="${PWD}/webcamoid-data"
cmake --build webcamoid-build --parallel 4
cmake --install webcamoid-build
```

## Building the packages

First at all clone the Webcamoid deploy tools repository.

```
git clone https://github.com/webcamoid/DeployTools.git
```

then run the deploy script as

```
export PYTHONPATH="${PWD}/DeployTools"
export DYLD_LIBRARY_PATH=$(dirname $(readlink /usr/local/bin/vlc))/VLC.app/Contents/MacOS/lib

python3 DeployTools/deploy.py \
    -d "${PWD}/webcamoid-data" \
    -c "${PWD}/webcamoid-build/package_info.conf" \
    -o "${PWD}/webcamoid-packages"
```
