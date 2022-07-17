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
$ git submodule update --recursive --remote 
$ ./configure.sh
$ cd Build/Darwin-clang-dynamic-Release
$ make -j 8
```

Graphite is generated in the `bin/` subdirectory.

*Note:* The third command (`git submodule update ...`) is optional. It gets
the latest version of the submodules.

