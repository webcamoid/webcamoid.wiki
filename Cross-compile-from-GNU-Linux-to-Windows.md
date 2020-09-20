This page explain how to setup your build environment if you want to compile Webcamoid for Windows or Wine while working in GNU/Linux.

**NOTE 1:** These instructions are focused in Arch Linux since I did not found an equivalent setup for other distros.  
**NOTE 2:** I will assume you already have installed Qt and Qt Creator in your system.

## Installing dependencies ##

Webcamoid uses Martchus' Qt packages for building binaries for Windows, you can find them in AUR or precompiled, [see here](https://github.com/Martchus/PKGBUILDs) for more information. [Here](https://github.com/webcamoid/webcamoid/blob/76222a8691b8b8e7f6a2611e675979a6c0ee3ece/ports/ci/travis/install_deps.sh#L210) you can check all required dependencies.

## Configuring Qt Creator ##

1. Open Qt Creator and go to menu _Tools > Options > Kits_.
2. In **Qt Versions**, Press **Add** and select _/usr/i686-w64-mingw32/lib/qt/bin/qmake_ and _/usr/x86_64-w64-mingw32/lib/qt/bin/qmake_, and in **Version name** put **Qt %{Qt:Version} in PATH (lib, MinGW i686)** and **Qt %{Qt:Version} in PATH (lib, MinGW x86_64)** respectively.
3. In **Compilers**,  Press **Add MinGW** and select 

   C++: _/usr/bin/i686-w64-mingw32-g++_ and _/usr/bin/x86_64-w64-mingw32-g++_  
   C: _/usr/bin/i686-w64-mingw32-gcc_ and _/usr/bin/x86_64-w64-mingw32-gcc_  
4. In **Debuggers**, Press **Add** and select _/usr/bin/i686-w64-mingw32-gdb_ and  _/usr/bin/x86_64-w64-mingw32-gdb_.
5. In **Kits**, Press **Add** and fill the fields as:
  
   **Name**: Desktop Qt %{Qt:Version} %{Compiler:Name}  
   **Device type**: Desktop  
   **Compiler C/C++**: MinGW  
   **Debugger**: MinGW GDB  
   **Qt version**: the MinGW Qt version you configured just before  
6. With Webcamoid project open, go to **Projects** tab.
7. Select the MinGW kit you configured just before.
8. In _Build > Build Steps > Additional arguments_, write  

   PREFIX=/webcamoid

## Running Webcamoid in Wine ##

Now you must create a _webcamoid/project_priv/win32/webcamoid.bat_ file so you can launch Webcamoid in Wine from Qt Creator, the contents of the launcher is as follow:

    SET PATH=%cd%\libAvKys\Lib;%cd%\project_priv\win32;%cd%\project_priv\win32\ffmpeg\bin;Z:\usr\i686-w64-mingw32\bin;%PATH%
    StandAlone\webcamoid -r -p "%cd%\libAvKys\Plugins" --vcam "%cd%\libAvKys\Plugins\VirtualCamera\src\dshow\VirtualCamera\AkVirtualCamera.plugin"

    pause

Then in Qt Creator:

1. Go to _Projects > Run > Run Settings_.
2. In **Run configuration** press _Add > Custom Executable_, and fill the fields as:  
   
   **Executable**: wineconsole  
   **Command line argumments**: _project_priv/win32/webcamoid.bat_  
   **Working directory**: %{buildDir}

Then you will be ready to build, launch and test Webcamoid in MinGW and Wine.
