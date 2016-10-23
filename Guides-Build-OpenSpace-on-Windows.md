This page began as the Few-Frills How-To for building on Windows 10, but now we are trying to fill it in with more details.   Please help give us feedback on what needs to be improved. 

Quick summary:

1. Install [Development Tools](#tools)
    1. Install [CMake](#cmake)
    1. Install [Visual Studio](#Visual Studio 2015)
    1. Install [NASM](#nasm)
1. Build/Install  Libraries
    1. [Qt5)(#qt5)
    1. [Boost](#boost)
    1. SGCT
1. Build OenSpace
    1. BuildOpenSpace
1. [Notes](#notes)

## Development Tools
#### CMake
- If you are upgrading from version 3.4 or earlier, uninstall first
- Download and run the [CMake installer](https://cmake.org/download/#latest) (July 28, 2016 [direct download](https://cmake.org/files/v3.6/cmake-3.6.1-win32-x86.msi))

#### Visual Studio 2015
[Visual Studio 2015](http://www.visualstudio.com) is the standard Interactive Development Environment (IDE) for Windows, and you'll want the newest version of the Microsoft C++ compiler to go with it.

#### NASM
- Download and run the [nasm installer](http://www.nasm.us/) (July 28, 2016 [direct download](http://www.nasm.us/pub/nasm/releasebuilds/2.12.02/win64/nasm-2.12.02-installer-x64.exe))

## Build/Install Libraries

##### Advice on directory structure
Building OpenSpace will be easier if you follow a few guidelines about where you put the source code and where you build OpenSpace the the libraries it needs.
- OpenSpace depends on several other software components, which are loaded as git submodules when you do a recursive clone.  These are all in the `ext/` subdirectory.   One of these is a library called Ghoul, and Ghoul has it's own submodules, in `ext/Ghoul/ext/`.
- OpenSpace also depends on some libraries that are separate, like SGCT and Boost.   These should be built in a "nearby" directory.   So one strategy that could make things easier is to create a common directory (we'll called it `develop` and then clone the various components in that directory.   Then OpenSpace would be in `develop/OpenSpace`, and SGCT in `develop/SGCT`, and Boost would be in `develop\Boost`.

#### Qt5
- Download and run the [Qt5 installer](http://www.qt.io/download-open-source/) (July 28, 2016 [direct download](http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe))
- Add Qt5 to your Path
    - `Control Panel` -> `System and Security` -> `System` OR right click `This PC` ->  `Properties`
    - Choose `Advanced system settings` -> `Environment Variables`
    - Find `Path` and choose `Edit`
    - Add Qt5 with `New` and set it to `C:\Qt5\<version>\msvc2015_64\bin`
    - Apply your changes and reboot

Problems may occur when starting an exe that depend on Qt if multiple versions of Qt exists on the system and an incorrect DLL is found. If the OpenSpace Launcher gives error messages related to a Qt DLL, a workaround is to copy the correct Qt DLLs (Qt5Core.dll, Qt5Cored.dll, Qt5Gui.dll, Qt5Guid.dll, Qt5Widgets.dll and Qt5Widgetsd.dll) to the build directory, or to the directory where the exe is located.

#### Build Boost
As of this writing it's necessary on Windows to build Boost from source.  Don't use a pre-compiled binary. 
- Download and extract the [Boost source](http://www.boost.org/users/download/#live) to `develop\Boost`. 
- Navigate to `develop\boost_<version>` in a Windows command prompt and run `bootstrap.bat`
- Build `b2 address-model=64`

#### Build SGCT
(this part was missing)

## Build OpenSpace

1. Checkout OpenSpace **recursively** using SourceTree[*](#sourcetree), SmartGit, or the command line. 
You probably want the `develop` branch (for the newest features or for development) or the `master` branch (for a working, stable version).   The command line git command is:
    `git clone --recursive --branch develop https://github.com/OpenSpace/OpenSpace.git`[*](#git)
1. Create a `build` sub-directory.   Your Visual Studio Solution file will live here.
1. Open CMake and set "Where is the source code:" to the `<openspace repo dir>`
1. Set "Where to build the binaries:" to the `<openspace build dir>`
- Run Configure in CMake. Expect errors.
- Set`NASM` path `C:\Users\<username>\AppData\Local\bin\NASM\nasm.exe` or to your install location
- Set `Boost_INCLUDE_DIR` variable to your Boost build `C:\boost_<version>` or to your install location
- Configure again, then Generate your CMake files
- Open the OpenSpace project in `<openspace build dir>/OpenSpace.sln` and compile `ALL_BUILD`
- Run `Launcher.exe` and sync, or `OpenSpace.exe <args>` from `<openspace repo dir>/bin/openspace/Debug/`

## Notes
##### SourceTree
- We recommend using SourceTree or the command line instead of Visual Studio's Team Explorer. The Team Explorer does allow you to work with git repositories: however, it doesn't do a great job working with GitHub, especially with submodules and recursive cloning.

##### CMake
- You can create variables ahead of configuration by using the "Add Entry" button, just make sure you set the variable to PATH vs. FILEPATH as appropriate.
- Create your build directory to store the configuration files anywhere outside the source files. This is where the Xcode project file will be generated by CMake. It's not required to be named `build` but that's common. You can keep it in the top level of your repository.
- When in doubt File -> Delete Cache and start again.

##### git
- You might find it easier to [use SSH](https://help.github.com/articles/generating-an-ssh-key/) instead of HTTPS, especially if you're using Two-Factor Authentication with GitHub.
- If you use the command line interface for `git`, remember that OpenSpace has many submodules. You'll want to `git clone --recursive` and/or use the `git submodule` commands. The `submodule` commands will need to be run in both the main repository and `ext/ghoul`.