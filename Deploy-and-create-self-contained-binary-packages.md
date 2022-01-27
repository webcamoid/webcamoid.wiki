This page is for those who already have successfully compiled Webcamoid following the [build instructions](https://github.com/webcamoid/webcamoid/wiki/Raw-build-and-install). Once Webcamoid compiled, you can create self-contained binary packages that contains all required dependencies for distribution or storage purpose.

## Type of packages supported ##

- **Portable**: This package is simply a compressed file containing a RBS (Raw Binary Structure) where you have direct access to all required dependencies (executable, libraries, plugins, etc.), this allow you to tweak Webcamoid, for example, removing plugins you don't need, adding new plugins, making tests and debug, and so on. This also serves as a package that can be carried between different computers.
- **Installable**: This package adds an installer GUI to the RBS, so you just need to follow the classic click-click-istall procedure to install Webcamoid on the computer. The package is designed to install Webcamoid in a fixed place, and modify the environment according to that place, integrating Webcamoid to it (creating shortcuts, menu entries, adding new icons, etc.).
- **AppImage**: Only available for GNU/Linux, this package contains the RBS but bundled inside a static ELF executable, this is a portable package, but unlike **Portable** package, this package is perceived and treated as an unique entity, and the AppImage protect and preserves the RBSs internal file permissions from file systems that doesn't support *nix file permissions (like FAT or NTFS). Also, the AppImage allow you to extract, modify and repack the RBS if you want.
- **Android APK**: Only available for Android targets. This produces an APK ready to use in Android.

## Supported build and target systems ##

- POSIX: This includes GNU/Linux, FreeBSD, and all POSIX compliant systems where you can compile Webcamoid. In GNU/Linux **Portable** (tar.xz), **Installable** (QtIFW) and **AppImage** is available. In other systems only the **Portable** is available.
- POSIX to Windows: This requires MinGW and Wine to have installed in your system. This will create **Portable** (zip) and **Installable** (NSIS installer) packages for Windows.
- Windows: **Portable** (zip) and **Installable** (NSIS installer) packages are supported.
- Mac: **Portable** (dmg) and **Installable** (pkg) packages are supported.
- Android: Only the **APK** build is supported.

## Dependencies ##

- [Python 3](https://www.python.org/)
- [Mingw-w64](https://mingw-w64.org/doku.php) (Windows only)
- [Wine](https://www.winehq.org/) (When cross-compiling to Windows)
- [Qt Installer Framework](http://download.qt.io/official_releases/qt-installer-framework/)
- [NSIS](https://nsis.sourceforge.io/Download) (Windows only)
- [appimagetool](https://github.com/AppImage/AppImageKit) (GNU/Linux only)

## Deploy ##

First at all clone the Webcamoid deploy tools repository.

```
git clone https://github.com/webcamoid/DeployTools.git
```

then run the deploy script as

```
python3 DeployTools/deploy.py \
    -d "${INSTALL_PREFIX}" \
    -c "${BUILD_PATH}/package_info.conf" \
    -o "${PACKAGES_DIR}"
```

The **INSTALL_PREFIX** variable is the path where the binaries files are copied when running the ```make install``` (or similar) command. **BUILD_PATH** is the folder created when building Webcamoid. **PACKAGES_DIR** is where you want your packages to be saved.  
If you have any doubt you can guide your self with all available deploy examples located at _webcamoid/ports/ci/build_target/deploy.*_, [here](https://github.com/webcamoid/webcamoid/tree/master/ports/ci).

## Platform notes ##

For GNU/Linux users, if you want to run the packages in newer and older distros, you must compile and create the packages in old enough systems, please read [here](https://github.com/AppImage/AppImageKit/wiki/Creating-AppImages#creating-portable-appimages) and [here](https://github.com/AppImage/AppImageKit/wiki/Desktop-Linux-Platform-Issues) for a very comprehensive guide.  
From POSIX to Windows deploy, the deploy script will search for dependencies in the same directory where Qt is installed, following **qmake -query** directives.  
For Mac users, the deploy script may be able to work with both official Qt releases and Homebrew.  
For Window users, the deploy script may be able to work with both official Qt releases and MSYS2.  
The Android APK build has only be tested in GNU/Linux host, it may work in other operating system with a few modifications.
