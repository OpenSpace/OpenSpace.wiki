# Developer Tools

Install the following tools:
 - Git 2.7+
 - GCC 7.1+
 - CMake 3.8+

To install the above tools, type `sudo pkg install git cmake git gcc7-devel`.


# Libraries

Install the following libraries:
 - cspice (compile, install by yourself, and rename cspice.a and csupport.a to libcspice.a and libcsupport.a for convenience.)
 - libGL (`sudo pkg install libGL`)
 - GLEW (`sudo pkg install glew`)
 - Freeimage (`sudo pkg install freeimage`)
 - libsysinfo (`sudo pkg install libsysinfo`)
 - libinotify (`sudo pkg install libinotify`)
 - GDAL (`sudo pkg install gdal`)

Some other libraries will be needed....

# Compilation

## remove minizip line in assimp/CMakeLists.txt.

To avoid linking issues of minizip, remove next line

    use_pkgconfig(UNZIP minizip)

in ext/ghoul/ext/assimp/CMakeLists.txt.

### Background

use_pkgconfig macro defined in cmake-modules/FindPkgMacros.cmake doesn't work for FreeBSD at now. FindPkgMacros.cmake depends on FindPkgConfig.cmake that is contained in cmake distribution, and it doesn't work for FreeBSD because FreeBSD's pkgconfig dir is ${PREFIX}/libdata/pkgconfig that is different with usual one. This directory structure is not considered by FindPkgCOnfig.cmake. Thiis issue will be fixed if merge-request is accepted: [ Merge request !1108 on gitlab at kitware](https://gitlab.kitware.com/cmake/cmake/merge_requests/1108)