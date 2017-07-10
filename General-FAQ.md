## Launcher ##

  1. Unable to start due to error `This application failed to start because it could not find or load the Qt platform plugin "windows". Available platform plugins are: minimal, offscreen, windows.`
    - Setting the environment variable: `QT_QPA_PLATFORM_PLUGIN_PATH=%QTDIR%\plugins\platforms\`
    - Source: http://stackoverflow.com/questions/20495620/qt-5-1-1-application-failed-to-start-because-platform-plugin-windows-is-missi
