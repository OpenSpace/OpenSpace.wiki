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
