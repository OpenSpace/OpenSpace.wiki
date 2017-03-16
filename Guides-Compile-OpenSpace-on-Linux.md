#Developer Tools
Install the following tools:
* git
* GCC 5.4+
* CMake 3.4+
* OpenGL 4.1+

# Libraries
Install the following libraries:
* GLEW
* SOIL is the recommended image library for Linux (`sudo apt-get install libsoil`). While FreeImage seems to work well with OpenSpace on other platforms, problems have been encountered while using this on Linux
* NASM   `sudo apt-get install nasm`
* Install other libraries using `sudo apt-get install <libname>`:
  * `libxrandr-dev`
  * `libxinerama-dev`
  * `xorg-dev`
  * `qt5-default`
  * `libcurl4-ssl-dev` (use `libcurl4-openssl-dev` if Ubuntu)
  * `libboost-dev`
  * `libboost-chrono-dev`
  * `libboost-system-dev`
  * `libboost-date-time-dev`
  * `libboost-thread-dev`
  * `libgdal-dev`

# OpenSpace
Obtain the source code (develop branch in this case)
* `git clone --branch develop --recursive https://github.com/OpenSpace/OpenSpace.git`
* `cd OpenSpace`
* `git checkout develop`

# Set up the build and run CMake
* `mkdir build`
* `cd build`
* `cmake ..`
* In CMake, run (c)onfigure and resolve any issues that are listed.
* Set the variable to CMAKE_BUILD_TYPE to `Release` (recommended) or `Debug`
* Run (g)enerate Makefile
* Check the path in CMAKE_CXX_COMPILER, then exit CMake and type `/usr/bin/c++ --version` (or whatever path is) and verify the version is high enough.
* `make`

# Troubleshooting

Make sure that you are using the correct version of gcc/g++  
* Double check `CMAKE_CXX_COMPILER` and `/usr/bin/c++ --version` to be sure.   

Error: libstdc++.so.6: could not read symbols: Missing DSO from command line  
* try using g++ instead of gcc.

Error: GLSL 3.00 is not supported. Supported versions are: 1.10, 1.20, 1.30, 1.00 ES, and 3.00 ES  
* export MESA_GL_VERSION_OVERRIDE=4.3  
