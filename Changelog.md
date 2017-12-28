## Next release
  - Tentative name:  Prerelease 16 (Beta)
  - Tentative date:  2018-01-01
  -
  - On-screen information about friction
  - Spherical mirror projection
  - Added Spout output configuration file
  - TUIO touch interface implementation
  - Added Digital universe datasets
  - First implementation of automatic fading of objects based on distance
  - Fixed bug that prevented separate GUI window from working
  - Added MacBook touch bar items
  - Added Rotation method that stays fixed to a specified body
  - Improved the behavior of billboard sizes by limiting minimum/maximum size
  - Added Loadingscreen to appear while a scene is loading
  - Added implementation to allow scenes to load multithreaded
  - Improved tooltip handling
    - Only show tooltips after one second of hovering
    - Added ability to disable tooltips
  - Added new MOLA hillshade dataset for Mars
  - Added new ERSI hi-resolution images for Earth
  - Added support for multiple ImGUI contexts used for multiple windows
  - Added scene for Voyager 1 and Voyager 2
  - Changed the default length of Uranus to prevent SPICE errors that would case Uranus' trail to query positions before 1850
  - Improved informational text telling the user that a shutdown is imminent
  - Enabled the manual sorting of items in the user interface
  - Added simplified GUI mode and shifted GUI activation keys (F1 -> F3  and F2 is new simplified GUI)
  - Added ability to execute global initialization scripts
  - Added ability to query the current binding of keys
  - Added ability to change the range of the delta time slider
  - Added ability to specify exponents for all numeric sliders
  - Added WMS server for Mars color map
  - Prevent crash from happening when too many texture units are requested
  - Added Dashboard mechanism to customize on-screen text display
  - Enabled atmospheric scattering around planets


## Prerelease 15 (ASTC) 
  - Finished: [50fd93](https://github.com/OpenSpace/OpenSpace/commit/50fd9309ba9dc9e5d73bf4bde3b0d6014bb75287)