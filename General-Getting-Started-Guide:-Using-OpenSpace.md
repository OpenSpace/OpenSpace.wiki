Once you get OpenSpace to build, it's time to run it.  This page will eventually be a set of cogent notes on how to get started, with links to more details.   Now it's a mish-mash of info, but it's better than nothing.

There are two executables, `Launcher.exe` and `OpenSpace.exe`.   The first helps manage data, and can be used to launch the second.   The visual display is created by `OpenSpace.exe`, but you should (usually) not run it directly.   (Note:  this is confusing, and the developers are somewhat aware of it and considering ways to change this, but that's how it is now.)

## Initial Sync

The data used by OpenSpace includes a number of very large data files, which cannot be stored on github.   The first time you fire up a fresh build or install of OpenSpace you need to "Sync" it to download some or all of these data files.  






1. The first thing you should do is run `Launcher.exe`, which will set up some additional directories (if they don't already exist) and download some additional files (Alex, what?)

1.  Then run `OpenSpace.exe`

 
A great deal of information about getting started with OpenSpace may be found at
http://openspaceproject.com/?page_id=596  (this will be migrated to this page over time)



## Keyboard Commands
To give keyboard commands to OpenSpace, press the `backtick` key (under the tilde at the upper left on a US keyboard). OpenSpace will respond to keyboard commands, which are listed here: [[OpenSpace Keyboard Commands]]

## Alex Bock [14:45]  
1. There is `F1` to get the ImGUI up and running
2. After the first run, look in the `documentation` folder. It has a `LuaScripting.html` file that contains a short description of all available scripts

## Navigation via mouse
To "fly" using OpenSpace using the mouse, press and hold one of these buttons (or combos) and move the mouse:
- left mouse button - rotate position around the central object
- middle mouse button - roll  (never use roll in a theatre, it makes people sick)
- right mouse button - zoom in or out
- CTRL+left mouse - pitch and yaw camera direction away from central object
