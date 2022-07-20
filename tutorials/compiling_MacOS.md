# Graphite compilation on MacOS

Prerequisites
-------------
- CMake
- C++ compiler (clang)

Quick compilation guide
-----------------------
```
$ git clone --recurse-submodules https://github.com/BrunoLevy/GraphiteThree.git
$ cd GraphiteThree
$ ./configure.sh
$ cd Build/Darwin-clang-dynamic-Release
$ make -j 8
```

Graphite is generated in the `bin/` subdirectory.

Additional information
----------------------
To get latest version of submodules:
```
   git submodule update --recursive --remote
```   
