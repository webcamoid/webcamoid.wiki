Please, read the [raw build guide](https://github.com/webcamoid/webcamoid/wiki/Raw-build-and-install) and [deploy guide](https://github.com/webcamoid/webcamoid/wiki/Deploy-and-create-self-contained-binary-packages) before reading this guide, there you will find all available configurations to tweak the build.

## Installing dependencies ##

### Arch

Install the following packages from the [AUR](https://aur.archlinux.org/):

```
sudo pacman -S \
    cmake \
    gradle \
    ninja \
    jdk8-openjdk \
    jre8-openjdk \
    jre8-openjdk-headless \
    python-pip
```

### Debian and Ubuntu

```
sudo apt-get install \
    cmake \
    gradle \
    ninja-build \
    openjdk-8-jdk \
    openjdk-8-jre \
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
    java-1.8.0-openjdk \
    java-1.8.0-openjdk-devel \
    python3-pip
```

### Mageia

```
dnf install \
    cmake \
    gradle \
    ninja \
    java-1.8.0-openjdk \
    java-1.8.0-openjdk-devel \
    python3-pip
```

### OpenSUSE 

```
zypper in \
    cmake \
    gradle \
    ninja \
    java-1_8_0-openjdk \
    java-1_8_0-openjdk-devel \
    python3-pip
```

### Installing Android SDK and NDK

Installing the Android SDK:

```
SDKVER=7583922
wget -c "https://dl.google.com/android/repository/commandlinetools-linux-${SDKVER}_latest.zip"
mkdir -p android-sdk
unzip -q -d android-sdk "commandlinetools-linux-${SDKVER}_latest.zip"
```

Installing the Android NDK:

```
NDKVER=r22b
wget -c "https://dl.google.com/android/repository/android-ndk-${NDKVER}-linux-x86_64.zip"
unzip -q "android-ndk-${NDKVER}-linux-x86_64.zip"
mv -vf "android-ndk-${NDKVER}" android-ndk
```

**NOTE**: Replace **SDKVER** and **SDKVER** with the version of the SDK and NDK versions that you want to use.

### Installing Android development packages

```
export ANDROID_PLATFORM=24
export ANDROID_BUILD_TOOLS_VERSION=28.0.3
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
    "platforms;android-${ANDROID_PLATFORM}" \
    "tools"
```

**NOTE**: Replace **ANDROID_PLATFORM** with the minimum platform required to run Webcamoid, platform 24 (Android 7.0) is the minimum supported. Also replace **ANDROID_BUILD_TOOLS_VERSION** with whatever version you want to use.

### Installing Qt

You can install Android Qt official binaries using [aqtinstall](https://github.com/miurahr/aqtinstall) as follows:

```
QTVER_ANDROID=5.15.2
pip install -U pip
pip install aqtinstall
aqt install-qt linux android "${QTVER_ANDROID}" android -O "${PWD}/Qt"
```

## Building Webcamoid ##

## Building the APK ##
