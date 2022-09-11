# Graphite compilation on Windows

Prerequisites
-------------
- git [here](https://git-scm.com/download/win) _use 64-bit Git for Windows Setup._
- Tortoise git [here](https://tortoisegit.org/) _optionnal, adds context menus to file browser, convenient_
- CMake [here](https://cmake.org/download/) _use cmake-xxxx-windows-x86_64.msi  IMPORTANT: select "Add CMake to system path for all users"_
- Visual C++ [here](https://visualstudio.microsoft.com/) _use community version_

Quick compilation guide
-----------------------
- git clone --recurse-submodules
`https://github.com/BrunoLevy/GraphiteThree.git` _(if you installed Tortoise git, right click in current folder, git clone, enter repository address, select `recursive` checkbox)_
- open `GraphiteThree` folder
- double click on `configure.bat` _it should display a message that solution was generated_
- open `Build/Windows/GraphiteThree.sln` in VisualStudio
- set `Release` mode (default is `Debug`)
- build solution

Graphite is generated in the `Build\Release\bin` subdirectory.
To start it from Visual C++, right click on GRAPHITE/binaries/Graphite in the
solution explorer and set it as the startup project. Then `<Ctrl><F5>`
starts Graphite (or `<F5>` to start Graphite in the debugger).


Compiling plugins
-----------------

Create the file `GraphiteThree/plugins/OGF/Plugins.txt` (you can copy
`GraphiteThree/plugins/OGF/Plugins.txt.sample`) and for each plugin
you want to compile, add a line with:
```
add_subdirectory(PluginName)
```
where PluginName is one of `WarpDrive` (optimal transport), `RayTracing` (to display
transparent surfaces) or `gompy` (Python interoperability for Graphite).

Then reconfigure and rebuild Graphite.

Getting the latest version of submodules
----------------------------------------

To get latest version of submodules, in a terminal 
  (or using `git shell here` if you installed Tortoise git):
```
   git submodule update --recursive --remote
```   
