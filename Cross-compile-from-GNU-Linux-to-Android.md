Please, read the [raw build guide](https://github.com/webcamoid/webcamoid/wiki/Raw-build-and-install) and [deploy guide](https://github.com/webcamoid/webcamoid/wiki/Deploy-and-create-self-contained-binary-packages) before reading this guide, there you will find all available configurations to tweak the build.

## Installing dependencies ##

### Arch

Install the following packages from the [AUR](https://aur.archlinux.org/):

```
sudo pacman -S \
    cmake \
    gradle \
    ninja \
    jdk17-openjdk \
    jre17-openjdk-headless \
    python-pip
```

### Debian/Ubuntu

```
sudo apt-get install \
    cmake \
    gradle \
    ninja-build \
    openjdk-17-jdk \
    openjdk-17-jre \
    python3-pip
```

Then set Java 8 as the default run time environment.

```
sudo update-alternatives --set java /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
```

### Fedora/CentOS

```
dnf install \
    cmake \
    gradle \
    ninja-build \
    java-17-openjdk \
    java-17-openjdk-devel \
    python3-pip
```

### Mageia

```
dnf install \
    cmake \
    gradle \
    ninja \
    java-17-openjdk \
    java-17-openjdk-devel \
    python3-pip
```

### OpenSUSE 

```
zypper in \
    cmake \
    gradle \
    ninja \
    java-17-openjdk \
    java-17-openjdk-devel \
    python3-pip
```

### Installing Android SDK and NDK

Installing the Android SDK:

```
SDKVER=11076708
wget -c "https://dl.google.com/android/repository/commandlinetools-linux-${SDKVER}_latest.zip"
mkdir -p android-sdk
unzip -q -d android-sdk "commandlinetools-linux-${SDKVER}_latest.zip"
```

Installing the Android NDK:

```
NDKVER=r27
wget -c "https://dl.google.com/android/repository/android-ndk-${NDKVER}-linux-x86_64.zip"
unzip -q "android-ndk-${NDKVER}-linux-x86_64.zip"
mv -vf "android-ndk-${NDKVER}" android-ndk
```

**NOTE**: Replace **SDKVER** and **SDKVER** with the version of the SDK and NDK versions that you want to use.

### Installing Android development packages

```
export ANDROID_PLATFORM=24
export ANDROID_BUILD_TOOLS_VERSION=34.0.0
export JAVA_HOME=$(readlink -f /usr/bin/java | sed 's:bin/java::')
export ANDROID_HOME="${PWD}/android-sdk"
export ANDROID_NDK="${PWD}/android-ndk"
export ANDROID_NDK_HOME=${ANDROID_NDK}
export PATH="${JAVA_HOME}/bin/java:${PATH}"
export PATH=":${ANDROID_HOME}/tools:${PATH}"
export PATH="${ANDROID_HOME}/tools/bin:${PATH}"
export PATH="${ANDROID_HOME}/cmdline-tools/bin:${PATH}"
export PATH="${ANDROID_HOME}/platform-tools:${PATH}"
export PATH="${ANDROID_HOME}/emulator:${PATH}"
export PATH="${ANDROID_NDK}:${PATH}"

sdkmanager \
    --sdk_root="${ANDROID_HOME}" \
    "build-tools;${ANDROID_BUILD_TOOLS_VERSION}" \
    "platform-tools" \
    "platforms;android-${ANDROID_MINIMUM_PLATFORM}" \
    "platforms;android-${ANDROID_TARGET_PLATFORM}" \
    "tools"
```

**NOTE**: Replace **ANDROID_PLATFORM** with the minimum platform required to run Webcamoid, platform 24 (Android 7.0) is the minimum supported. Also replace **ANDROID_BUILD_TOOLS_VERSION** with whatever version you want to use.

### Installing Qt

You can install Android Qt official binaries using [aqtinstall](https://github.com/miurahr/aqtinstall) as follows:

```
QTVER_ANDROID=6.7.2
pip install -U pip
pip install aqtinstall
aqt install-qt linux android "${QTVER_ANDROID}" android -O "${PWD}/Qt"
```

## Building Webcamoid ##

```
QTVER_ANDROID=6.7.2
#export TARGET_ARCH=armeabi-v7a
export TARGET_ARCH=arm64-v8a
#export TARGET_ARCH=x86
#export TARGET_ARCH=x86_64
export ANDROID_PLATFORM=24
export JAVA_HOME=$(readlink -f /usr/bin/java | sed 's:bin/java::')
export ANDROID_HOME="${PWD}/android-sdk"
export ANDROID_NDK="${PWD}/android-ndk"
export ANDROID_NDK_HOME=${ANDROID_NDK}
export ANDROID_NDK_HOST=linux-x86_64
export ANDROID_NDK_PLATFORM=android-${ANDROID_PLATFORM}
export ANDROID_NDK_ROOT=${ANDROID_NDK}
export ANDROID_SDK_ROOT=${ANDROID_HOME}
export PATH="${JAVA_HOME}/bin/java:${PATH}"
export PATH="$PATH:${ANDROID_HOME}/tools:${ANDROID_HOME}/tools/bin"
export PATH="${PATH}:${ANDROID_HOME}/platform-tools"
export PATH="${PATH}:${ANDROID_HOME}/emulator"
export PATH="${PATH}:${ANDROID_NDK}"
export PATH="${PWD}/Qt/${QTVER_ANDROID}/android/bin:${PATH}"

mkdir -p webcamoid-build
cmake \
    -S webcamoid \
    -B webcamoid-build \
    -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER="${ANDROID_NDK}/toolchains/llvm/prebuilt/linux-x86_64/bin/clang" \
    -DCMAKE_CXX_COMPILER="${ANDROID_NDK}/toolchains/llvm/prebuilt/linux-x86_64/bin/clang++" \
    -DANDROID_NATIVE_API_LEVEL="${ANDROID_PLATFORM}" \
    -DANDROID_PLATFORM="${ANDROID_PLATFORM}" \
    -DANDROID_NDK="${ANDROID_NDK}" \
    -DCMAKE_TOOLCHAIN_FILE="${ANDROID_NDK}/build/cmake/android.toolchain.cmake" \
    -DANDROID_ABI="${TARGET_ARCH}" \
    -DANDROID_STL=c++_shared \
    -DCMAKE_FIND_ROOT_PATH="$(qmake -query QT_INSTALL_PREFIX)" \
    -DANDROID_SDK="${ANDROID_HOME}"
cmake --build webcamoid-build --parallel 4
```

## Building the APK ##

First at all clone the Webcamoid deploy tools repository.

```
git clone https://github.com/webcamoid/DeployTools.git
```

then run the deploy script as

```
QTVER_ANDROID=6.7.2
#export TARGET_ARCH=armeabi-v7a
export TARGET_ARCH=arm64-v8a
#export TARGET_ARCH=x86
#export TARGET_ARCH=x86_64
export ANDROID_PLATFORM=24
export ANDROID_BUILD_TOOLS_VERSION=34.0.0
export JAVA_HOME=$(readlink -f /usr/bin/java | sed 's:bin/java::')
export ANDROID_HOME="${PWD}/android-sdk"
export ANDROID_NDK="${PWD}/android-ndk"
export ANDROID_NDK_HOME=${ANDROID_NDK}
export ANDROID_NDK_HOST=linux-x86_64
export ANDROID_NDK_PLATFORM=android-${ANDROID_PLATFORM}
export ANDROID_NDK_ROOT=${ANDROID_NDK}
export ANDROID_SDK_ROOT=${ANDROID_HOME}
export PATH="${JAVA_HOME}/bin/java:${PATH}"
export PATH="$PATH:${ANDROID_HOME}/tools:${ANDROID_HOME}/tools/bin"
export PATH="${PATH}:${ANDROID_HOME}/platform-tools"
export PATH="${PATH}:${ANDROID_HOME}/emulator"
export PATH="${PATH}:${ANDROID_NDK}"
export PATH="${PWD}/Qt/${QTVER_ANDROID}/android/bin:${PATH}"
export KEYSTORE_PATH="${PWD}/keystores/debug.keystore"

cat << EOF > package_info_sdkbt.conf
[System]
sdkBuildToolsRevision = ${ANDROID_BUILD_TOOLS_VERSION}
EOF

python3 DeployTools/deploy.py \
    -d "webcamoid-build/android-build" \
    -c "webcamoid-build/package_info.conf" \
    -c "webcamoid-build/package_info_android.conf" \
    -c "${PWD}/package_info_sdkbt.conf" \
    -o webcamoid-packages
```
