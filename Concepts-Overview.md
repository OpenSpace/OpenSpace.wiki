# Main Configuration #
The main configuration file is `openspace.cfg` and is, as all other configuration files, written in Lua. An example:
```lua
return {
    SGCTConfig = "${SGCT}/single.xml",
    Scene = "${SCENE}/default.scene",

    Paths = {
        SGCT = "${BASE_PATH}/config/sgct",
        SCRIPTS = "${BASE_PATH}/scripts",
        SHADERS = "${BASE_PATH}/shaders",
        OPENSPACE_DATA = "${BASE_PATH}/data",
        SCENE = "${OPENSPACE_DATA}/scene",
        SPICE = "${OPENSPACE_DATA}/spice",
        MODULES = "${BASE_PATH}/modules",
        TESTDIR = "${BASE_PATH}/tests",
        CONFIG = "${BASE_PATH}/config",
        CACHE = "${BASE_PATH}/cache",
        FONTS = "${OPENSPACE_DATA}/fonts",
    },
    SpiceKernel = {
        Time = "${SPICE}/naif0011.tls",
        LeapSecond = "${SPICE}/pck00010.tpc",
    },
    Fonts = {
        Mono = "${FONTS}/Droid_Sans_Mono/DroidSansMono.ttf",
        Light = "${FONTS}/Roboto/Roboto-Regular.ttf"
    },
    Logging = {
        LogLevel = "Debug",
        ImmediateFlush = false,
        Logs = {
            { Type = "HTML", FileName = "${BASE_PATH}/log.html", Append = false }
        },
        CapabilitiesVerbosity = "Full"
    },
    LuaDocumentationFile = {
        Type = "text",
        File = "${BASE_PATH}/LuaScripting.txt"
    },
    PropertyDocumentationFile = {
        Type = "text",
        File = "${BASE_PATH}/Properties.txt"
    },
    ScriptLogFile = {
        Type = "text",
        File = "${BASE_PATH}/ScriptLog.txt"
    },
    DownloadRequestURL = "http://openspace.itn.liu.se/request.cgi",
    RenderingMethod = "Framebuffer"
    --RenderingMethod = "ABuffer"
}
```

### Important Things ###
- The `SGCTConfig` key describes a path to an XML configuration file that defines camera parameters (field-of-view, heading, pitch, roll). In this case, it is set to the `single.xml` which creates a single window.
- The `Scene` key describes the path to another Lua configuration file that describes the scene that should be loaded. Changing this value and restarting OpenSpace is the easiest way to change the scene.
- Under `Logging`, you can use the `LogLevel` to set the verbosity of log messages on the screen. Acceptable values are "Debug", "Info", "Warning", "Error", "Fatal", "None". For any value chosen, all messages of that log level and above are presented

# Scene Configuration #
The scene configuration files are located in `data/scene` and contain all the information necessary to set up a scene. That is, keyboard binding, default settings, which objects are contained in the scene, etc. An example:
```lua
function preInitialization()
    openspace.time.setTime(openspace.time.currentWallTime())
    dofile(openspace.absPath('${SCRIPTS}/bind_keys.lua'))
end

function postInitialization()
    openspace.printInfo("Setting default values")
    openspace.setPropertyValue("Sun.renderable.enabled", true)
    openspace.setPropertyValue("SunGlare.renderable.enabled", false)
    openspace.setPropertyValue("SunMarker.renderable.enabled", false)
    openspace.setPropertyValue("EarthMarker.renderable.enabled", false)
    openspace.setPropertyValue("Constellation Bounds.renderable.enabled", false)

    openspace.setPropertyValue("MilkyWay.renderable.transparency", 0.55)
    openspace.setPropertyValue("MilkyWay.renderable.segments", 50)

    openspace.printInfo("Done setting default values")
end

return {
    ScenePath = ".",
    CommonFolder = "common",
    Camera = {
        Focus = "Earth",
        Position = {1, 0, 0, 2},
    },
    Modules = {
        "sun",
        "mercury",
        "venus",
        "earth",
        "mars",
        "jupiter",
        "saturn",
        "uranus",
        "neptune",
        "stars",
        --"stars-denver",
        "milkyway",
        --"milkyway-eso",
        "constellationbounds",
    }
}
```

### Important things ###
The two functions `preInitialization` and `postInitialization` are called when the scene is loaded. You can use the prior to set the simulation time (here set to the time of the local machine) and perform key bindings (in this case by calling another script `scripts/bind_keys.lua`. The latter can be used to set the default values for objects in the scene. The important values to change is the list of `Modules`. All names in this list that are not commented out (that have the `--` before) have to be valid directories in `data/scene` and will be included in the scene. In this example, we add the entire solar system, the Digital Universe stars, a Milky Way background, and the bounds of the constellations.

# Interaction #

## Properties ##
Most of the user-facing changeable values are defined as `properties`. After executing OpenSpace once, you can find all of the properties in the `Properties.txt` file in the base directory. In the following, we will learn how to change these values.

## GUI ##
While OpenSpace is running, an on-screen GUI can be opened, which is per default mapped to the `F1` key. Many of the user-facing values can be changed here. The `SceneGraph Properties` window contains all of the objects in the scene with all their changeable values (for example and exaggeration factor for the size of an object, whether it should be shaded or not, etc). In clustered environments, the GUI will only show up on the Master machine.

## Console Scripting ##
Another way to interact with OpenSpace is to use the built-in console by pressing the key left. A command prompt (a red `$` sign with a white caret underneath) opens up that understands Lua commands. The `TAB` key can be used for auto-completion here. All commands defined by OpenSpace are explained in the `LuaScripting.txt` file in the base directory after the first program execution.

## Key Bindings ##
As mentioned above, it is possible to bind actions to keys for each scene. This is done in either the `preInitialization` or `postInitialization` function of the respective `.scene` file by executing the `openspace.bindKey` function. For example:
``lua
openspace.bindKey("F1", "openspace.gui.toggle()")
```
will bind the default key F1 to toggling the visibility of the GUI. 
```lua
openspace.bindKey("v", "openspace.time.setTime('2015-03-15T02:00:00.00')");
```
will change the time to the 15th of March 2015 when `v` is pressed.

The first argument is the name of a key (for example: "a", "Shift+a", "Ctrl+Alt+D", etc). The second argument is the Lua command (see above) that gets executed whenever the key is pressed.

The file `scripts/bind_keys.lua` can be executed in the `preInitialization` or `postInitialization` step using the line `dofile("${SCRIPTS}/bind_keys.lua")` which will set reusable default keys and define some useful helper functions (`scripts/common.lua`). These helper functions are:
- `helper.setCommonKeys()`: Set the default key bindings:
```lua
    openspace.bindKey("F1", "openspace.gui.toggle()")
    openspace.bindKey("F2", "openspace.setPerformanceMeasurement(true)")
    openspace.bindKey("F3", "openspace.setPerformanceMeasurement(false)")

    openspace.bindKey("PRINT_SCREEN", "openspace.takeScreenshot()")
    openspace.bindKey("SPACE", "openspace.time.togglePause()")

    openspace.bindKey("COMMA", "openspace.setRenderer('Framebuffer');")
    openspace.bindKey("PERIOD", "openspace.setRenderer('ABuffer');")

    openspace.bindKey("f", helper.property.invert('Interaction.rotationalFriction'))
    openspace.bindKey("Shift+f", helper.property.invert('Interaction.zoomFriction'))
```
- `helper.setDeltaTimeKeys({})`: A convenience method to bind different delta times to numeric keys. The argument to the function has to be a list (for example: `helper.setDeltaTimeKeys({1, 2, 5, 10, 20})`). The first ten arguments are bound to the keys 1-0, the second batch of ten are bound to Shift+1 - Shift+0, the third to Ctrl+1 - Ctrl-0 and the forth batch to Alt-1 - Alt-0

- `helper.property.invert(): This function will toggle a specific boolean property that is passed by name (see example above for rotational and zoom friction)

# Scene Graph Nodes #
Potential objects in the scene are grouped into directories in the `data/scene` folder. Each folder contains a single object or a group of objects that can be included into a scene by adding it to the `Modules` list of the loaded `.scene` file. For example the `earth` module contains only the information to render Earth, whereas the `newhorizons` module contains all the projectable planets and moons, as well as the trail of the spacecraft, and the spacecraft itself.

## Structure ##
Each directory must either recursively contain other directories or have a `.mod` file with the same name as the directory itself (for example, the `earth` directory contains an `earth.mod` file). This file describes (in Lua) the objects in the scene that are added if this module is loaded. An annotated example from the `earth.mod` (NOTE: references to auto-generated html documentation are given relative to the path where the repo was cloned):
```lua
return {
    -- Earth barycenter module
    {
        Name = "EarthBarycenter",  -- This is the name of the object and has to be unique
        Parent = "SolarSystemBarycenter", -- The parent of this newly defined object. The parent has to exist
        Transform = { -- This defines a transformation step for the object
            Translation = { -- The type of transformation (Translation | Rotation | Scale)
                            -- (see OpenSpace/documentation/Documentation.html#12-transform)
                Type = "SpiceTranslation", -- The type of translation (SpiceTranslation is currently the only option)
                                           -- (see OpenSpace/documentation/Documentation.html#space_translation_spicetranslation)
                Body = "EARTH", -- In this case, Spice requires a Body, a Reference (frame), and an Observer to determine the location
                Observer = "SUN",
                Kernels = "${OPENSPACE_DATA}/spice/de430_1850-2150.bsp" -- A list of kernel(s) to be loaded
            }
        }
    },
    -- Earth module
    {   
        Name = "Earth",
        Parent = "EarthBarycenter",
        Renderable = { -- A Renderable is something that will be rendered and shows up on the screen
            Type = "RenderablePlanet", -- In this case, it is of the type RenderablePlanet, which renders a planetary body
                                       -- (see OpenSpace/documentation/Documentation.html#newhorizons_renderable_planetprojection)
            Frame = "IAU_EARTH", -- The Spice frame and body used by RenderablePlanet to determine the incident light direction
            Body = "EARTH",
            Geometry = { -- This object defines the type of geometry that this RenderablePlanet is based on
                Type = "SimpleSphere", -- In this case a triaxial ellipsoid with all axes being the same 
                Radius = { 6.371, 6 }, -- The radius of the three axes
                Segments = 100 -- As a sphere has to be tesselated, this value determined the tessellation level
            },
            Textures = { -- A list of textures that can be loaded for the RenderablePlanet
                Type = "simple",
                Color = "textures/earth_bluemarble.jpg", -- The basic daytime texture
                Night = "textures/earth_night.jpg", -- The night side texture
                Height = "textures/earth_bluemarble_height.jpg" -- A height map that can show topological features
            },
            Atmosphere = { -- Parameters for atmosphere rendering
                Type = "Nishita", -- for example, values missing etc etc
                MieFactor = 1.0,
                MieColor = {1.0, 1.0, 1.0}
            }
        },
        Transform = {
            Rotation = { -- Rotation transformation on Earth which is independent of Earth's parent "EarthBarycenter"
                Type = "SpiceRotation", -- Currently only SpiceRotation supported (other options available in "Renderable" Rotation)
                                        -- (see OpenSpace/documentation/Documentation.html#space_transform_rotation_spice)
                SourceFrame = "IAU_EARTH", -- SPICE name for the rotation (SPICE has built-in rotations for planets and other celestial bodies)
                DestinationFrame = "GALACTIC", -- SPICE inertial reference frame for the rotation
            },
            Scale = { -- (see OpenSpace/documentation/Documentation.html#base_scale_static)
                Type = "StaticScale",
                Scale = 1, -- A simple static scaling transformation with a factor of 1
            },
        },
        GuiName = "/Solar/Planets/Earth" -- The identifier used to modify these values in the GUI
    },
    -- EarthTrail module
    {   
        Name = "EarthTrail",
        Parent = "SolarSystemBarycenter",
        Renderable = {
            Type = "RenderableTrailOrbit", -- Used to render a curve representing the orbital trail.
                                           -- (see OpenSpace/documentation/Documentation.html#base_renderable_renderabletrailorbit)
            Translation = {
                Type = "SpiceTranslation", -- SPICE is used to perform the translation, with built-in EARTH and SUN keywords
                Body = "EARTH",
                Observer = "SUN" -- The center of the orbit
            },
            Color = { 0.5, 0.8, 1.0 }, --Color of the trail in RGB normalized values
            -- StartTime = "2016 JUN 01 12:00:00.000", -- Optional timing parameters for start/stop/interval
            -- EndTime = "2017 JAN 01 12:00:00.000",
            -- SampleInterval = 3600
            Period = 365.242, -- Period of the orbiting body in earth days (used to fade the orbital path as it ages)
            Resolution = 1000 -- Number of line segments to use in the curve rendering
        },
        GuiName = "/Solar/EarthTrail"
    },
}
```
