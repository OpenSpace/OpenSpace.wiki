This page outlines the steps and resources required to compile OpenSpace on all platforms. You don't need to follow these instructions just to download and use an OpenSpace binary (when packages become available) but you currently need to be able to compile from source to get the latest version of OpenSpace.

There are also separate pages with more particular information for each platform: 
[[Windows|Guides/Compile OpenSpace on Windows]],
[[MacOS X|Guides/Compile OpenSpace on OSX]], 
and [[Linux|Guides/Compile OpenSpace on Linux]].


# 0. Hardware requirements #
  - OpenGL 4.0  - most new graphics cards have this capability, but sometimes you need to update your drivers.  Many older machines also have this capability, so this is not a hard requirement to fulfill.
  - A mouse makes navigation easier than using a trackpad, since you need both left and right mouse buttons.
  - Enough disk space:
    - 900 MB of disk space to clone the github repository
    - 650 MB of additional disk space to build OpenSpace
    - 10+ GB of disk space to hold the current OpenSpace dataset (about half for Scenes and half for SPICE kernels).  Expect that to grow as time goes on.
    - 56 GB of disk space if you want to compile Qt5 from source instead of installing binary libraries!

# 1. Developer Tools #
To compile OpenSpace on any platform you will need a Git client (preferably one that can deal with recursive submodules), the CMake utility, and a C++ compiler (and perhaps a full IDE, such as Xcode or Visual Studio).

## Git Client ##
Git is a popular source code management system (SCM) which is especially useful for collaboration and distributed work.  The source code and supporting files for OpenSpace are made available publicly via GitHub at https://github.com/OpenSpace/OpenSpace .    You will therefore need a git client to retrieve the source code.   OpenSpace uses git submodules, so you will find life is easier if your use a git client which supports   `clone --recursive` and `git submodule` commands.  (Not all do.  Xcode on Mac, for example, does not, so beware.)
  - [SourceTree](http://www.sourcetreeapp.com) A free and powerful Git client usable on both Windows and Mac, 
  - [SmartGit](http://www.syntevo.com/smartgit/) is another GUI Git client which runs on Windows and Mac and can do recursive cloning.   SmartGit is free for non-commercial use. 
  - The XCode IDE on Mac does not (yet) do recursive cloning or git submodule commands, but installing XCode does also make git available for the Command Line Interface (CLI) in the Terminal app, and the command line version of git does support the `--recusive` flag
  - On Linux you can simply install the git package with `yum` or `apt-get` and use the `git` command from the command line.

[Learning Git](http://pcottle.github.io/learnGitBranching) is a good, interactive webpage to learn the basics of using  Git


## CMake ##
[CMake](http://www.cmake.org) is a multi-platform project-generation tool.  OpenSpace uses CMake so that we can more easily configure and compile OpenSpace on Windows, Mac, and Linux.    Here's how to get it:
  - Windows: download and install the client from  http://www.cmake.org.   
  - MacOS X: Either install the client from http://www.cmake.org or download and compile from source.
  - Linux: You can install the package using either `yum` or `apt-get`, or download and compile from source.

We require CMake version 3 or above, and we suggest version 3.5 or above. 

If you favor the command line you can use the `cmake` command, but you might also like to know that you can use `ccmake`, which is CMake with an interactive curses interface (note the extra "c").

## Compiler / IDE ##
- [Visual Studio 2015](http://www.visualstudio.com) is the standard Interactive Development Environment (IDE) for Windows, and you'll want the newest version of the Microsoft C++ compiler to go with it
- [XCode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12) is the standard IDE on OSX.  You can get it from the Mac App store at no cost.
- On Linux you can install either g++ or clang compilers, using either yum or apt-get, and use either emacs or vi or any other editor of your choice.

# 2. Required libraries #
  - [SGCT](https://github.com/opensgct/sgct) is The Simple Graphics Cluster Toolkit, which was developed at C-Research, Linköping Universty. SGCT is included as a submodule in OpenSpace, so it will automatically be updated and built.
  - [NASM](http://www.nasm.us) is required to compile SGCT, and it has to be a version of nasm which supports 64 bit.  On Xcode on MacOS X comes with a preinstalled nasm which does not support 64 bit, which is automatically used; you will therefore need to install a newer version and point CMake to your own installed ```nasm``` instead. Suggested version: 2.12 or above.
  - [Boost](http://www.boost.org) is a C++ library that adds many different features, a sort-of staging ground for C++ standards.  If you decide to compile it manually, please refer to [here](http://www.boost.org/doc/libs/1_55_0/doc/html/bbv2/installation.html).  Please be sure to compile the library in 64 bit mode by invoking ```b2 address-model=64``` to compile the library. Suggested version: 1.60 or above
  - [Qt](http://www.qt.io/download) is a multi-platform GUI library. It's needed to create the Launcher, but it is not needed to compile the OpenSpace executable. If you decide to compile Qt manually, [[here|Ext/Qt]] are instructions on how to compile Qt 5 on Windows. Suggested version: 5.7 or above
  - [GDAL](http://www.gdal.org/) is the Geospatial Data Abstraction Library.  You'll need this if you want to use the new globe browsing feature of OpenSpace.  If you don't, then you can uncheck `OPENSPACE_MODULE_GLOBEBROWSING` inside CMake. Suggested version: 2.1.2 or above

# 3. Compiling #
Roughly speaking, here are the steps required to compile OpenSpace:

1. Clone the Git repository (including all submodules, so use `--recursive` or the equivalent)

1. Check-out the appropriate branch (```master``` for the latest stable version, ```develop``` includes the latest changes). (read [Branching Model](http://nvie.com/posts/a-successful-git-branching-model) for more information about git branches)

1. Start CMake and "configure" using the ```CMakeLists.txt``` file in the OpenSpace directory

1. Set the ```BOOST_DIR``` and ```BOOST_INCLUDE_DIR``` variables to point at boost (if it was not detected automatically).  ALteratively, set ```BOOST_ROOT``` to the top level directory of where you built Boost.

1. If you want to use the globe browsing feature you will need to compile GDAL, and in CMake check the box for `OPENSPACE_MODULE_GLOBEBROWSING`.  If you don't use GDAL you must uncheck this in the CMake configuration.

1. Once you have the configuration set with no errors, use CMake to "generate" a project file

1. Compile

### Platform-specific Instructions ###
More complete details specific to a given platform are given here:
1. [[Compile OpenSpace on OSX|Guides/Compile OpenSpace on OSX]]
1. [[Compile OpenSpace on Windows|Guides/Compile OpenSpace on Windows]]
1. [[Compile OpenSpace on Linux|Guides/Compile OpenSpace on Linux]]

# 4. After compiling #
- See the [[Getting Started Guide: Using OpenSpace| General/Getting Started Guide: Using OpenSpace]] page for how to get started with running and using OpenSpace.  The first time you run OpenSpace you should run the Launcher and sync at least one Scene to be able to view something (TODO: when packaging we want it to work right "out of the box" without a Sync or network connection).
- See the [[OpenSpace Layout|General/OpenSpaceLayout]] page for more information about the structure of OpenSpace directories
- See the [[Deploy to a Windows Machine|Guides/Deploy to a Windows Machine]] page for additional information about what goes where on Windows (and how to copy from one machine to another).

- The source code is written in C++14 with the feature set supported by Visual Studio 2015 Update 2. The available features are detailed [here](http://blogs.msdn.com/b/vcblog/archive/2015/06/19/c-11-14-17-features-in-vs-2015-rtm.aspx)

- Developers, before committing to the repository, read the post about [Structuring commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).   In general you can push to whatever feature branch you have been working on, but don't push directly to the "master" or "develop" branches.  Instead, send a "pull" request and one of the Codemasters will pull your branch into one of those branches.
 