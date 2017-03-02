#Compiling OpenSpace on MacOS X

This page describes the details of how to compile OpenSpace on MacOS X.   
For a more general overview for all platforms, see [[Getting Started Guide: Compiling OpenSpace|General Getting Started Guide: Compiling OpenSpace]]

##Quick summary:

1. Install the [Development Tools](#tools)
   1. Git client (one of SourceTree, SmartGit, or Git for Windows)
   1. [CMake](#cmake) to build Xcode configuration file
   1. [Homebrew](#Homebrew) to install libraries and other tools
   1. [Xcode](#Xcode) is the compiler and IDE on Mac
   1. [NASM](#nasm) 
1. Install or build the [Libraries](#Build/Install Libraries)
   1. [Qt5](#qt5)
   1. [Boost](#boost)
1. [Build OpenSpace](#Build OpenSpace)
1. [Notes](#notes)

## Development Tools
#### Git Client 
The source code for OpenSpace is distributed via [[GitHub|https://github.com/OpenSpace/OpenSpace]], and so you will need a git client to obtain a copy of the source code.   OpenSpace uses git submodules, so a client which can handle these gracefully is preferred.   These include:
   1. SourceTree
   1. SmartGit
   1. Git GUI (a part of the basic git [download](http://git-scm.com/download)  
Xcode includes git, but the Xcode IDE cannot deal with recursive submodules.  Once Xcode is installed, you can also use git via the command line in the Terminal app.
 
## Homebrew
Homebrew is billed as "the missing package manager" for OS X.  Homewbrew installs the stuff you need that apple didn't.   It's easy to install and uninstall packages with Homebrew.   See [http://brew.sh](http://brew.sh/) for instructions and to download and install Homebrew.

Once you have installed homebrew you can use it to install other useful utilities and libraries.  Specifically, to build OpenSpace you will need to do the following: 
```
    brew install nasm
    brew install glew
    brew install boost
    brew install freeimage
    brew install qt5 && brew link qt5 --force
```
See below for more information about freeimage[<sup>3</sup>](#freeimage) and Qt5[<sup>4</sup>](#qt5).  
Some brew installations miss those two links with newer Qt versions, 
so if they don't exist, you should create them:
```
    ln -s /usr/local/opt/qt5/mkspecs /usr/local/mkspecs 
    ln -s /usr/local/opt/qt5/plugins /usr/local/plugins 
````
Alternatively, you can go to the home pages for each of these open source software projects and download the source code and install the results.   Homebrew just makes it easier to get these libraries and tools installed so you can move forward to building OpenSpace.   (Also, as of this writing you can't build freeimage from the source code they distribute, so you'll have to install it via homebrew.)

##Xcode
Xcode is the Interactive Development Environment (IDE) tool for Mac.  It's how you compile code on a Mac.  It's a free install from the Mac App Store.

## OpenSpace
### Get the source with Git
Checkout OpenSpace/OpenSpace recursively using git.[<sup>1</sup>](#git)  You probably want either the `develop` branch (for the newest features) or the `master` branch (if you value stability).   If you are using git via the command line the command is:

 ```
  git clone --recursive --branch develop  https://github.com/OpenSpace/OpenSpace.git
```

If you forget to clone with `--recursive` you can recover with a set of git commands (once only) to initialize and update (clone, the first time) the appropriate submodules.   The commands (starting from the top level directory) are:

```
    git submodule init
    cd ext/ghoul
    git submodule init
    git submodule update --recursive
    cd ../../ext/sgct
    git submodule init
    git submodule update --recursive
    cd ../..
    git submodule update --recursive
``` 

If you are working with code on a different branch from the git repository, then whenever you checkout a different branch you should also say

```
    git submodule update --recursive
```

But you do not need to do `git submodule init` more than once.

### Configure with CMake
- Change to the OpenSpace  directory just created by cloning the git repo, and create a `build` directory.  (Your Xcode project file will live there.)
- Run the CMake utility, which will eventually generate the Xcode project file.  There are actually two ways you can do this:

 1. Run the GUI version of CMake (the CMake App that you installed from http://www.cmake.org).  Set the Build directory to the subdirectory you just created, and set the Source directory to the directory just above it.  Press the "Configure" button, and deal with any problems.

 1. Run the command line version of CMake which uses the curses library<sup>5</sup>, called `ccmake` (note the extra letter 'c').    In the Terminal app, change to the OpenSpace/build subdirectory and give the command `ccmake`, passing it the path to the source directory (which is just the directory above, aka the ".." directory).  You also want to tell it you will use Xcode as the generator (otherwise the default is to create Unix Makefiles).   Thus:

    ` ccmake -G Xcode .. `
 
- Within CMake, set `NASM` to  `/usr/local/bin/nasm`  (that's where Homebrew puts it (or at least a link to it), or where you should put it if you build nasm from source).   There is a default version of NASM installed on all Mac's, but it's not equipped to do 64bit code.
- Within CMake, confirm that `OPENSPACE_MODULE_NEWHORIZONS` is `ON` 
- Specify the type of build by setting `CMAKE_BUILD_TYPE` to either `Release` (recommended) or `Debug`
- If you built Boost from source then you need to tell CMake where it is.
- Do the "configure" step in CMake.  For the GUI version simply press the "Configure" button.  For the curses CLI version press "c". 
- Fix any other configuration errors.  You may have to tweak and adjust and re-run the configure step several times.  For example, it has been reported that if CMake cannot find the Qt5 libraries you might help it do so by setting the following:
  <blockquote>
 `Qt5Core_DIR=/usr/local/opt/qt5/lib/cmake/Qt5Core` <br/>
 `Qt5Gui_DIR=/usr/local/opt/qt5/lib/cmake/Qt5Gui`        <br/>
 `Qt5Network_DIR=/usr/local/opt/qt5/lib/cmake/Qt5Network`     <br/>
 `Qt5Widgets_DIR=/usr/local/opt/qt5/lib/cmake/Qt5Widgets`     <br/>
  </blockquote>

### Generate with CMake
- Do the "generate" step in CMake.  This will  create the Xcode project file, in the build subdirectory.
Using the GUI version simply press the "Generate" button.   For the curses CLI version press "g". 
  
### Build and Run
- Open the Xcode OpenSpace project `build/OpenSpace.xcodeproj`.  Since you are already doing so much with the CLI you can do this with 

    `open OpenSpace.xcodeproj`

- Select the target/scheme `ALL_BUILD` (if it isn't already) and build it (pull down Product -> Build)
- Verify build type (`Release` | `Debug`) by browsing to Product -> Scheme -> Edit Scheme -> Info tab -> Build Configuration.
- Your source code and bin directory will be in the top-level OpenSpace directory (just above the build subdirectory)
- Run `open -n Launcher.app` or `OpenSpace <args>` from `OpenSpace/bin/openspace/Release/`
 

## Notes

1.    
##### git
 - You might find it easier to [use SSH](https://help.github.com/articles/generating-an-ssh-key/) instead of HTTPS, especially if you're using Two-Factor Authentication with GitHub .
 - If you use the command line interface for `git`, remember that OpenSpace has many submodules. You'll want to `git clone --recursive` and/or use the `git submodule` commands. The `submodule` commands will need to be run in both the main repository and `ext/ghoul`.
 - Feel free to use a git client app instead, like Xcode or [SourceTree](https://www.sourcetreeapp.com/). Make sure you get your submodules though.
 - Did I mention to make sure you get your submodules?

1.    
##### ccmake
 - `ccmake` is the curses interface to CMake.
 -  Create a build directory to store the configuration files anywhere outside the source files.  This is where the Xcode project file will be generated by CMake. It's not required to be named `build` but that's common. You can keep it in the top level of your repository.
 -  It's easiest to run `ccmake` in the build directory, like so: `cd <build dir>; ccmake -G Xcode <repo dir>`
 -  Press `c` to configure your CMake files. Some configurations will require you to run the configure multiple times before you can generate.
 -  Scroll up and down using the arrow keys, press Enter/Return to toggle or edit a value, again to confirm it.
 -  When you make changes, confgure with `c` again: you won't be able to generate the build files until you do.
 -  `t` will toggle advanced mode.
 -  `g` will generate the files.
 -  `e` to exit the errors/warning/help screen and take you back to the configuration so you can update it as necessary.
 -  `q` will quit without generating changes.
 -  When in doubt, `rm` in your CMake build directory and start again.

1.    
##### FreeImage
You could also `brew` [DevIL](http://openil.sourceforge.net/) or install [SOIL](http://www.lonesock.net/soil.html), but [FreeImage](http://freeimage.sourceforge.net/) is most actively maintained

1.    
##### Qt5
If you'd like to install Qt5 from source, note that it can take a very long time (~3 hours on a relatively new laptop) and take up a very large amount of storage (around 55GB!)

1.     
##### Curses
Curses is the Unix "cursor functions" library, which can be used to create a sort of Graphical User Interface (GUI) in a terminal environment.  Thus the `ccmake` version of CMake acts like the full GUI App, but runs in a terminal window.