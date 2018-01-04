This wiki covers the use of the OpenSpace console, which allows precise details of a scene to be accessed or controlled. The console is an advanced tool, and a basic understanding of OpenSpace properties and namespaces is recommended before using it.

## Basic Use ##
The console is opened using the \` backtick character (below ~ on most keyboards). A **>** prompt will appear, where commands can be entered. Pressing \` again hides the console. Just as in a normal terminal window, a command is typed and executed using the Enter key. If there is a problem with the command, an error message will appear at the bottom of the screen.

On startup, OpenSpace auto-generates documentation files in html format in the `documentation/` folder. Since these documentation files are "living documents" that are always up-to-date, they should always be consulted for specific details. In contrast to these auto-generated reference documents, this wiki is intended to explain how to use these commands, what value they provide, and in what situations they are useful.

`LuaScripting.html` contains a summary of the commands that can be entered in the console. This document shows that there are different categories of commands available.

Some of the command specifics are covered in the sections below.

## Command Expansion / Globbing ##
OpenSpace's console supports command expansion, or globbing, which refers to a single command affecting multiple properties or representing multiple actions. Just as multiple files can be specified using the `*` wildcard in an operating system console, multiple properties can be set with a command.