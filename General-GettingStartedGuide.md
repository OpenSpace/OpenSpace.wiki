This page outlines the steps and resources required to build OpenSpace.   You don't need to follow these instructions just to download and use an OpenSpace binary
# 0. Hardware requirements #
  - OpenGL 4.2
  - 56GB of disk space (if you want to build Qt5 from source)

# 1. Developer Tools #


## Windows ##
  - [SourceTree](http://www.sourcetreeapp.com) A free and powerful Git client usable or Windows and Mac
  - [Visual Studio 2015](http://www.visualstudio.com)
  - [CMake](http://www.cmake.org) A multi-platform project-generation tool

## Mac ##
- [SourceTree](http://www.sourcetreeapp.com) A free and powerful Git client usable or Windows and Mac
- [XCode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12) The standard IDE on OSX. 
- [CMake](http://www.cmake.org) A multi-platform project-generation tool

Compiling SGCT requires that [NASM](http://www.nasm.us) is installed on the system and included in the system path. On Mac OS, Xcode comes with a preinstalled nasm which does not support 64 bit, which is automatically used; you will need to point CMake to your own installed ```nasm``` instead.

# 2. Required libraries #
  - [SGCT](https://github.com/opensgct/sgct) The Simple Graphics Cluster Toolkit developed at C-Research, Linköping Universty.  (requires NASM -- see above)
  - [Boost](http://www.boost.org) A C++ library that adds many different features, a sort-of staging ground for C++ standards. If you decide to build it manually, please refer to [here](http://www.boost.org/doc/libs/1_55_0/doc/html/bbv2/installation.html). Please be aware to build the library in 64 bit mode by invoking ```b2 address-model=64``` to build the library.
  - [Qt](http://www.qt.io/download) A multi-platform GUI library. If you decide to build Qt manually, [[here|Ext/Qt]] are instructions on how to build Qt 5 on Windows.

# 3. Compiling #
### How-To's & Walkthroughs ###
1. [[Build OpenSpace on OSX|Guides/Build OpenSpace on OSX]]
1. [[Build OpenSpace on Windows|Guides/Build OpenSpace on Windows]]
1. [[Build OpenSpace on Linux|Guides/Build OpenSpace on Linux]]
1. [[Deploy to a Windows Machine|Guides/Deploy to a Windows Machine]]

### General Guide ###
1. Clone the Git repository
2. Check-out the appropriate branch (```master``` for the latest stable version, ```develop``` includes the latest changes). (read the [Branching Model](http://nvie.com/posts/a-successful-git-branching-model) for more information about the branches)
3. Start CMake and configure using the ```CMakeLists.txt``` file in the OpenSpace directory
4. Set the ```SGCT_ROOT_DIR``` variable to point at the base directory of SGCT
5. Set the ```BOOST_DIR``` and ```BOOST_INCLUDE_DIR``` variables to point at boost (if it was not detected automatically)
6. Generate a project file
7. Compile

# 4. After compiling #
- See the [[OpenSpace Layout|General/OpenSpaceLayout]] page for more information about the structure of OpenSpace
- The source code is written in C++14 with the feature set supported by Visual Studio 2015 Update 2. The available features are detailed [here](http://blogs.msdn.com/b/vcblog/archive/2015/06/19/c-11-14-17-features-in-vs-2015-rtm.aspx)
- Before committing to the repository, read the post about [Structuring commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
- [Learning Git](http://pcottle.github.io/learnGitBranching) is a good, interactive webpage to learn the basics of interacting with Git and recommended to check out