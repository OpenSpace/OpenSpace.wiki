This page is for general (platform independent) and specific (platform dependent) information about creating installer packages for OpenSpace.   

If you are a developer, or in any case if you've just built OpenSpace from source, there is a shortcut for copying the proper files to another machine, described here: [[Deploy to a Windows Machine|Guides Deploy to a Windows Machine]]   This page is for constructing an installer package for distribution to general users.


## Directory Structure
Out of all the directories in the OpenSpace source tree and build directory, these are the ones that need to be packaged for the client computer.

| Directory | Approx. Size | Description |
| --- | --- | --- |
| bin      | ?? | Executable files |
| config   | ?? | configuration files |
| data     | | |
| data/scene | | |
| data/spice | | |
| data/fonts| |  |
| modules  | | |
| scripts  | | |
| shaders | | |

## Environment Variables/Registry

## Platform Specific

### Windows
How to create an MSI installation database for Windows)

### Mac OS X
(How to create a .pkg file for Mac)

### Linux
(General notes for installing on Linux)
#### Debian/Ubuntu
(Specific to creating a .deb package)
#### Fedora/Red Hat
(Specific to creating a .rpm package)
