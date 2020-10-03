Please, read the [raw build guide](https://github.com/webcamoid/webcamoid/wiki/Raw-build-and-install) and [deploy guide](https://github.com/webcamoid/webcamoid/wiki/Deploy-and-create-self-contained-binary-packages) before reading this guide, there you will find all available configurations to tweak the build.  

Build from Qt Creator
=====================

1. Install [MSYS2](https://www.msys2.org/).
2. Install the required [dependencies](https://github.com/webcamoid/webcamoid/blob/7f1cb129b36e5dd1a9284e3b5682f9841caad1a6/ports/ci/appveyor/install_deps.sh#L36).
3. Intall Qt Creator from homebrew (```pacman -S mingw-w64-x86_64-qt-creator``` or ```pacman -S mingw-w64-i686-qt-creator```).
4. Open *Webcamoid.pro* file with Qt creator.
5. Go to **Projects** tab. 
6. This step is optional but may be useful.  
    6.a) You can enable **Shadow build** to put all compiled and generated files in a different folder and leave source directory clean. In the **Build directory** write for example _C:\[path]\webcamoid-shadow_ to put compiled files there.  
    6.b) In **Additional arguments** you can add **CONFIG+=silent** to reduce compile verbosity, and make compile errors easier to notice.
    6.c) In **Build Steps > Make > Make arguments** add **-j[number of supported CPU threads]** to speed up build, for example **-j4**.  
7. This step is also optional but let you create the installer and portable packages. Enabling deploy scripts may slow down the build a lot, so you are advised to disable this if you are just debugging.  
    7.a) In **Build Steps > Add Build Step > Custom Process Step**, in **Command** add the path to **Python** interpreter, for example _C:\Program Files\Python\pythonw.exe_.  
    7.b) In **Argumments** add _C:\[path]\webcamoid\ports\deploy\deploy.py_.  
    7.c) You can disable this step checking the 🛇 icon near to **Details**.  
8. In **Build & Run > Run > Command line arguments** add:
  
```
-r -p C:\[path]\webcamoid\libAvKys\Plugins --vcam C:\[path]\webcamoid\libAvKys\Plugins\VirtualCamera\src\dshow\VirtualCamera
```
   
   **Note**: If you enabled **Shadow build** replace _C:\[path]\webcamoid_ with the shadow build folder.  
  
9. In **Run Environment** find **Path** variable and add _C:\[path]\ffmpeg\bin;_ at beginning.  
10. In the left bar, in :computer: on top of the run button, in the **Run** column select **StandAlone**.  
11. Build and run the project.
