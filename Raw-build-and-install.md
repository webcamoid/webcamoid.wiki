## Dependencies ##

The main Webcamoid's dependency is Qt, and it can compile without any other dependency although you will miss a lot of features and will probably not work at all. Webcamoid can detect which development libraries you have installed in your system and enable support in the build according to it, then you will be able to select which library you want to use at run-time for each task.

**General dependencies**

* [Qt](https://www.qt.io/) >= 5.15.x (QtBase, QtDeclarative, QtQuickControls 2, QtSvg)
* [CMake](https://cmake.org/) >= 3.16

The following are operating system targeting dependencies.

**GNU/Linux**

* [linux-api-headers](http://www.gnu.org/software/libc) >= 3.6.x
* [akvcam](https://github.com/webcamoid/akvcam) (Optional recommended for virtual camera support, not required for build)
* [v4l2loopback](https://github.com/umlaeute/v4l2loopback) (Optional for virtual camera support, not required for build)
* [PipeWire](https://pipewire.org/) >= 0.3.x (Optional for screen capture in Wayland)

**Mac**

* [Xcode Command Line Tools](https://developer.apple.com/xcode/) (```xcode-select --install``` from a terminal)

**Windows**

* [MSYS2](https://www.msys2.org/)

**Android**

* [OpenJDK](https://openjdk.java.net/) == 8
* [Android SDK](https://developer.android.com/studio) (Command line tools)
* [Android NDK](https://developer.android.com/ndk/downloads) >= r22b
* Android platform >= 24

You need at least one library for each category.

**Codec frameworks**

* [FFmpeg](http://ffmpeg.org/) >= 4.2 (*recommended*)
* [GStreamer](http://gstreamer.freedesktop.org/) >= 1.6

**Audio playback**

* [libpulse](http://www.freedesktop.org/wiki/Software/PulseAudio) (*recommended*)
* [ALSA](http://www.alsa-project.org/main/index.php/Main_Page)
* [JACK Audio Connection Kit](http://www.jackaudio.org/)

**Video playback**

* [libVLC](https://www.videolan.org/vlc/libvlc.html) (*recommended*)

**Video capture**

This libraries are optional but extends functionalities for video capture.

* [V4l-utils](https://www.linuxtv.org/wiki/index.php/V4l-utils) (extra formats for the webcam)
* [libuvc](https://github.com/ktossell/libuvc) (webcam support independent from operating system, **BUGGY**)

**Virtual camera management (GNU/Linux only)**

These programs allow user to add and remove the virtual webcam from the UI. These programs are not required for build.

* [pkexec](https://www.freedesktop.org/wiki/Software/polkit/)

## Build and install ##

You can build Webcamoid with the following commands:

    cd webcamoid
    cmake -S . -B webcamoid-build BUILD_FLAGS_GOES_HERE
    cmake --build webcamoid-build --parallel 4
    cmake --install webcamoid-build

**Note**: These commands are the generic way of compiling Webcamoid, it can differ a lot in each operating system and build environment. Please read the whole documentation for each operating system in the [wiki](https://github.com/webcamoid/webcamoid/wiki).

## Build flags ##

### General build options ###

- **BUILDDOCS=1**: Build documentation files **STUB**
- **INSTALLDEVHEADERS=1**: Install development headers **API IS UNSTABLE**
- **STATIC_BUILD=1**: Build Webcamoid statically **EXPERIMENTAL**

### Disable features ###

Webcamoid has a modular design, if you disable some feature during build you can build it later without rebuilding the entire project again, just building the required submodule.

- **NOALSA=1**: Disable ALSA support at build
- **NOAVFOUNDATION=1**: Disable AVFoundation support at build
- **NOCOREAUDIO=1**: Disable CoreAudio support at build
- **NOCOREMEDIAIO=1**: Disable Mac virtual camera support at build
- **NODSHOW=1**: Disable DirectShow support at build
- **NOFFMPEG=1**: Disable FFmpeg support at build
- **NOGSTREAMER=1**: Disable GStreamer support at build
- **NOJACK=1**: Disable JACK support at build
- **NOLIBUVC=1**: Disable libuvc support at build
- **NOMEDIAFOUNDATION=1**: Disable Microsoft Media Foundation support at build
- **NOPULSEAUDIO=1**: Disable PulseAudio support at build
- **NOV4L2=1**: Disable V4L2 support at build
- **NOV4LUTILS=1**: Disable V4L-utils support at build
- **NOWASAPI=1**: Disable WASAPI support at build
- **NOVCAM=1**: Disable virtual camera support
- **NOVIDEOEFFECTS=1**: No build video effects
- **NOLRELEASE=1**: No rebuild translations
