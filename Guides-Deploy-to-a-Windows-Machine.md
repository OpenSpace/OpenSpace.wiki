You've got your Visual Studio build running smoothly on your development machine. There's a simple way to deploy OpenSpace to another machine without installing libraries and building it again - you can merely copy the necessary files to a new location.

## Deploy OpenSpace

1. Your new machine will still require Visual Studios C++ libraries, so make sure the same version is installed on it, or install both the [Visual C++ 2015 Redistributable Update 2](https://www.microsoft.com/en-us/download/details.aspx?id=51682) BROKEN LINK and the [Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784).
1. Run the Launcher and sync on your development machine (we recommend this because localizing the Launcher with Qt is more complicated).
1. After you've synced, create a new `openspace` folder. Copy your `openspace.cfg`
 as well as the `bin`, `config`, `data`, `modules`, `scripts`, and `shaders` directories to it.
1. Drop this directory on your new machine, run `openspace\bin\openspace\<Debug, Release>\OpenSpace.exe`, and profit.