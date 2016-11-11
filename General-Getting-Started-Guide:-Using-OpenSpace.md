Once you get OpenSpace to build, it's time to run it.   Here is a brief overview of what you need to know to get started.

There are two executables, `Launcher.exe` and `OpenSpace.exe`.   The first helps manage data, and can be used to launch the second.   The visual display is created by `OpenSpace.exe`, but you should (usually) not run it directly.   (Note:  this is confusing, and the developers are somewhat aware of it and considering ways to change this, but that's how it is now.)  Instead, you run `Launcher.exe` and then it will "launch" `OpenSpace.exe` when you push the "Start" button.

## Initial Sync

The data used by OpenSpace includes a number of very large data files, which cannot be stored on github.   The first time you fire up a fresh build or a new install of OpenSpace you need to "Sync" it to download some or all of these data files.   The first time you run either executable it will also create several additional subdirectories, including subdirectories called `cache` and `documentation`.

1. To perform the Sync you should run `Launcher.exe`, and then press the `Sync` button at the bottom.
 
1. At the top of the window that pops up there is a list of "Scene" which can be loaded.   The default is to check them all, but that may take a long time to download everything.  To get started quickly just check the "default" button (white means it is selected, black means it is not selected).   You might check one other if it's something you are interested in exploring.  You can always come back and check more Scenes and download them later, as you go along.

1. Once you've selected the Scene(s) you want, press `Syncronize Data` to initiate the download.   You'll see a status display of the files or modules being downloaded as it progresses.  This could take a long time, depending on your internet connection.  (Also, it uses the [BitTorrent](http://www.bittorrent.com/) protocol, which may be blocked or throttled by your institution if you are at a school or college.)

A great deal of information about getting started with OpenSpace may be found at
http://openspaceproject.com/?page_id=596  (this will be migrated to this page over time)

## Viewing with OpenSpace

After the initial Sync completes, close the Sync window by pressing `Close`, and then push the `Start` button.  This will pop up a window with the OpenSpace display.

When you are one, go back to the Launcher window and press the `Cancel` button.

### Navigation via mouse
To "fly" using OpenSpace using the mouse, press and hold one of these buttons (or combos) and move the mouse:
- left mouse button - rotate position around the central object
- middle mouse button - roll  (never use roll in a theatre, it makes people sick)
- right mouse button - zoom in or out
- CTRL+left mouse - pitch and yaw camera direction away from central object

### Editing Internal Settings
Press the `F1` bring up a menu of possible internal OpenSpace settings.  These will be documented on a separate page.  For now, one of the items you may be interested in is setting the `Origin`.

When a submenu is open, you'll find the close button in the upper right corner.  It looks like a circle, but will get an "X" when you move the mouse over it.  Click to close the submenu.

The main menu is closed by pressing `F1` again. 

### Keyboard Commands
To give keyboard commands to OpenSpace, press the `backtick` key (under the tilde at the upper left on a US keyboard). OpenSpace will respond to keyboard commands, which are listed here: [[OpenSpace Keyboard Commands]]



### Exiting OpenSpace

When you are done, press `Cancel` on the Launcher window.