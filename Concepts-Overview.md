# Configuration #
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

## Important Keys ##
- The `SGCTConfig` key describes a path to an XML configuration file that defines camera parameters (field-of-view, heading, pitch, roll). In this case, it is set to the `single.xml` which creates a single window.
- The `Scene` key describes the path to another Lua configuration file that describes the scene that should be loaded. Changing this value and restarting OpenSpace is the easiest way to change the scene.
- Under `Logging`, you can use the `LogLevel` to set the verbosity of log messages on the screen. Acceptable values are "Debug", "Info", "Warning", "Error", "Fatal", "None". For any value chosen, all messages of that log level and above are presented