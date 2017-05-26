This page began as the Few-Frills How-To for building on Windows 10, but now we are trying to fill it in with more details.   Please help give us feedback on what needs to be improved. 

Quick summary:

1. [Development Tools](#tools)
   1. Git client (one of SourceTree, SmartGit, or Git for Windows)
   1. [CMake](#cmake)
   1. [Visual Studio](#Visual Studio 2017)
   1. [NASM](#nasm)
1. [Build/Install Libraries](#Build/Install Libraries)
   1. [Qt5](#qt5)
   1. [Boost](#boost)
1. [Build OpenSpace](#Build OpenSpace)
1. [Notes](#notes)

## Development Tools
#### Git Client 
The source code for OpenSpace is distributed via [[GitHub|https://github.com/OpenSpace/OpenSpace]], and so you will need a git client to obtain a copy of the source code.   OpenSpace uses git submodules, so a client which can handle these gracefully is preferred.   These include:
   1. SourceTree
   1. SmartGit
   1. Git GUI (a part of the basic git [download](http://git-scm.com/download) or Visual Studio)
 
#### Visual Studio 2017
[Visual Studio 2017](http://www.visualstudio.com) is the standard Interactive Development Environment (IDE) for Windows.  The "community" version is a free download.   When you install it, be sure to select "Custom" configuration and select the C++ compiler -- it is not included by default.   You can also select a git client here ("Git GUI").   Installation could take a while (like an hour or so, depending on the machine). 

#### CMake
- Download and run the [CMake installer](https://cmake.org/download/#latest) (July 28, 2016 [direct download](https://cmake.org/files/v3.6/cmake-3.6.1-win32-x86.msi))
- If you are upgrading from version 3.4 or earlier, uninstall first.   We require CMake 3.5 or newer.

#### NASM
- NASM (the Netwide Assembler) is needed to build SGCT.   Download and run the [nasm installer](http://www.nasm.us/) (July 28, 2016 [direct download](http://www.nasm.us/pub/nasm/releasebuilds/2.12.02/win64/nasm-2.12.02-installer-x64.exe))

- By default, NASM is installed in the local user's AppData folder, not in the main Program Files directory.  As a result, most developer tools cannot find it without some help.   There are two ways to solve this issue:

1. Add NASM to your 'Path' environment variable.  This is the easiest and longest lasting solution.   
    1. From the Start Menu open the Control Panel, then System & Security -> System -> Advanced Settings.   
    1. Under the `Advanced` tab find and press the `Environment Variables` button.  
    1. Highlight the `Path` variable, and press the `Edit` button.
    1. Press the `New` button to open a new line, and enter the following:  `%USERPROFILE%\AppData\Local\NASM`
2. Add the path to NASM in your CMake configuration. 
    1. After launching CMake, enter `NASM` in the Search field.   There should be an entry for `NASM`  under `Ungrouped Entries`.
    1. Change the value to the path to `nasm.exe`, specifically `C:\Users\\\<username>\AppData\Local\NASM`


## Build/Install Libraries

##### Advice on directory structure
Building OpenSpace will be easier if you follow a few guidelines about where you put the source code and where you build OpenSpace the the libraries it needs.
- OpenSpace depends on several other software components, which are loaded as git submodules when you do a recursive clone.  These are all in the `ext/` subdirectory.   One of these is a library called Ghoul, and Ghoul has it's own submodules, in `ext/Ghoul/ext/`.
- OpenSpace also depends on some libraries that are separate, like Qt and Boost.   These should be built in a "nearby" directory.   So one strategy that could make things easier is to create a common directory (we'll called it `develop` and then clone the various components in that directory.   Then OpenSpace would be in `develop/OpenSpace`, and Boost would be in `develop\Boost`.

#### Qt5
- Download and run the [Qt5 installer](http://www.qt.io/download-open-source/) (July 28, 2016 [direct download](http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe))
- Add Qt5 to your Path
    - `Control Panel` -> `System and Security` -> `System` OR right click `This PC` ->  `Properties`
    - Choose `Advanced system settings` -> `Environment Variables`
    - Find `Path` and choose `Edit`
    - Add Qt5 with `New` and set it to `C:\Qt\<version>\msvc2015_64\bin`  (here `version` is likely either "5.6" or "5.7")
    - Apply your changes and reboot

Problems may occur when starting an exe that depend on Qt if multiple versions of Qt exists on the system and an incorrect DLL is found. If the OpenSpace Launcher gives error messages related to a Qt DLL, a workaround is to copy the correct Qt DLLs (Qt5Core.dll, Qt5Cored.dll, Qt5Gui.dll, Qt5Guid.dll, Qt5Widgets.dll and Qt5Widgetsd.dll) to the build directory, or to the directory where the exe is located.

#### Build Boost
As of this writing it's necessary on Windows to build Boost from source.  Don't use a pre-compiled binary. 
- Download and extract the [Boost source](http://www.boost.org/users/download/#live) to `develop\Boost`. 
- You may need to run the VS2015 x64 Ntive Tools Command Prompt for bootstrap to work properly.
- Navigate to `develop\boost_<version>` in a Windows command prompt and give the command `.\bootstrap.bat`
- When bootstrapping is done, give the command  `.\b2 address-model=64`

## Build OpenSpace
#### Get via Git
Checkout OpenSpace **recursively** using SourceTree, SmartGit, or the command line. 
You probably want the `develop` branch (for the newest features or for development) or the `master` branch (for a working, stable version).   The command line git command is:
    `git clone --recursive --branch develop https://github.com/OpenSpace/OpenSpace.git` 

#### Build OpenSpace
1. Create a `build` sub-directory under the OpenSpace source directory created above by cloning the git repository.   For example, `develop\OpenSpace`.   Your Visual Studio Solution file will live in the build subdirectory. 
1. Open CMake and set "Where is the source code:" to the directory you just cloned from github, for example `develop/OpenSpace`. 
1. Set "Where to build the binaries:" to the build subdirectory, eg. `develop\OpenSpace\build`
1. Press the `Configure` button in CMake.  Expect errors, which you will then correct:
 - The first time you press `Configure` you are asked to select a "generator" for the project.  Select "Visual Studio 14 2015 Win64"  (the Win64 is the important part)
 - Specify the type of build by setting `CMAKE_BUILD_TYPE` to either `Release` (_strongly recommended, see notes below_) or `Debug`. Also, see note for switching between `Release` and `Debug` in Visual Studio.
 - In CMake, change the existing `NASM` variable to `C:\Users\<username>\AppData\Local\bin\NASM\nasm.exe` or wherever it was installed.   It has to be set to the executable, but the browse button will only let you select the folder.   After you do so, add "NASM.exe" to the filepath.
 - In CMake, add an entry for BOOST_ROOT, which is a PATH, and set the value to the top-level directory of where you build Boost (above).  For example, `develop\boost_1_61_0`. If Cmake can not find and use the BOOST_ROOT directory, try setting BOOST_INCLUDEDIR to the directory where you built boost.
 - Configure again, as needed, until you resolve all the errors (except anything that says "this warning is for project developers")
 - You can start over by pulling down "File->Delete Cache".
 - Press the `Generate` button.   This creates the Visual Studio Solution (.sln) file and supporting Project (.vcxproj) files.  
1. Navigate to the build directory and open the main Solution file, called `OpenSpace.sln` 
1. Right-click on the ALL_BUILD target and select "Build" 
1. Run `Launcher.exe` and sync, or `OpenSpace.exe <args>` from `OpenSpace/bin/openspace/Release/`

## Notes
##### CMake
- You can create variables ahead of configuration by using the "Add Entry" button, just make sure you set the variable to PATH vs. FILEPATH as appropriate.
- Create your build directory to store the configuration files anywhere outside the source files.   It's not required to be named `build` but that's common. You can keep it in the top level of your repository.
- Unlike the Mac & Linux platforms, the Windows Debug version will run _much_ slower than its Release counterpart.
- When in doubt File -> Delete Cache and start again.
- When switching between `Release` and `Debug` configuration in Visual Studio, there has been cases where some targets aren't getting rebuilt properly. Therefore, highlight `tinythreaddp`, `tinyxml2static` and `VRPN` in the solution, right click and select `Rebuild Selection` _after_ changing build configuration.
- To execute cmake from visual studio command line, cmake args must be passed with -D<cmake flag>:

        set PATH=%PATH%;C:/Qt/<version>/msvc2015_64/bin/
        cd develop/OpenSpace 
        mkdir build & pushd build
        cmake -DNASM=C:\Users\<user>\AppData\Local\NASM/nasm.exe -DBOOST_ROOT=C:\Users\<user>\Documents\boost_1_63_0 -DCMAKE_BUILD_TYPE=Release -G "Visual Studio 14 2015 Win64" ..
        popd
        cmake --build build --config Release

##### git
- You might find it easier to [use SSH](https://help.github.com/articles/generating-an-ssh-key/) instead of HTTPS, especially if you're using Two-Factor Authentication with GitHub.
- If you use the command line interface for `git`, remember that OpenSpace has many submodules. You'll want to `git clone --recursive` and/or use the `git submodule` commands. The `submodule` commands will need to be run in both the main repository and `ext/ghoul`.