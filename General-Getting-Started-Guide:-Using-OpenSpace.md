Once you get OpenSpace to build, or have installed it from a .zip file, it's time to run it.   Here is a brief overview of what you need to know to get started.

There are two executables, `Launcher.exe` and `OpenSpace.exe`.   The first helps manage data, and can be used to launch the second.   The visual display is created by `OpenSpace.exe`, but you should (usually) not run it directly.   (Note:  this is confusing, and the developers are somewhat aware of it and considering ways to change this, but that's how it is now.)  Instead, you run `Launcher.exe` and then it will "launch" `OpenSpace.exe` when you push the "Start" button.

## Initial Sync

The data used by OpenSpace includes a number of very large data files, which cannot be stored on github.   The first time you fire up a fresh build or a new install of OpenSpace you need to "Sync" it to download some or all of these data files.   The first time you run either executable it will also create several additional subdirectories, including subdirectories called `cache` and `documentation`.

1. To perform the Sync you should run `Launcher.exe`, and then press the `Sync` button at the bottom.
 
1. At the top of the window that pops up there is a list of "Scene" which can be loaded.   The default is to check them all, but that may take a long time to download everything.  To get started quickly just check the "default" button (white means it is selected, black means it is not selected).   You might check one other if it's something you are interested in exploring.  You can always come back and check more Scenes and download them later, as you go along.

1. Once you've selected the Scene(s) you want, press `Syncronize Data` to initiate the download.   You'll see a status display of the files or modules being downloaded as it progresses.  This could take a long time, depending on your internet connection.  (Also, it uses the [BitTorrent](http://www.bittorrent.com/) protocol, which may be blocked or throttled by your institution if you are at a school or college.)

## Viewing with OpenSpace

After the initial Sync completes, close the Sync window by pressing `Close`, and then push the `Start` button.  This will pop up a window with the OpenSpace display.

When you are one, go back to the Launcher window and press the `Cancel` button.

### Navigation via mouse
Navigation in OpenSpace is based on the central object of the Scene, which is called called the "Origin".  You can change your viewpoint around the origin using mouse motion.   You must press and hold a button (or combination of buttons) while you move the mouse.
- Left mouse button - rotate position around the origin
- Middle mouse button - roll  (never use roll in a theatre, it makes people sick!)
- Right mouse button - zoom in or out (by moving the mouse forward or backwards)
- CTRL+left mouse - pitch and yaw camera direction away from the origin

### Editing Internal Settings
Press the `F1` brings up a menu of possible internal OpenSpace settings.  These will be documented on a separate page.  For now, two of the items you may be interested in are setting the `Origin` (the central object in the Scene) and the `Delta Time`, which controls how fast time passes in the simulation relative to real-world time.   The menu for the `Origin` is a scroll-down menu.   For `Delta Time` you can either slide the mouse across the field to change the value like a slider, or type a numerical value.

When a submenu is open, you'll find the close button in the upper right corner.  It looks like a circle, but it will becin an "X" when the mouse pointer moves over it.  Click the "X" to close the submenu.

The main menu is closed by pressing `F1` again (there is no "X" in the upper right corner -- should there be?)

### Keyboard Commands
To give keyboard commands to OpenSpace, press the `backtick` key (under the tilde at the upper left on a US keyboard). OpenSpace will respond to keyboard commands, which are listed here: [[OpenSpace Keyboard Commands]]

### Exiting OpenSpace

When you are done, press `Cancel` on the Launcher window.

## Configuration Files

All main configuration starts with the file `openspace.cfg` in the main  OpenSpace folder.  This file is read first upon startup, and it references two other configuration files, identified by the `SGCTConfig` and `Scene` keys.

More configuration file information is at 
http://openspaceproject.com/?page_id=596  (this will be migrated to this page over time)


