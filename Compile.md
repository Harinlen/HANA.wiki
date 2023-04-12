# Dependencies

You have to install the following tools to compile HANA.

 - A C++ compiler supports C++11 standards. (GCC >= 4.8.1, MSVC >= 19.0, Clang >= 3.0)
 - CMake (>=3.0)

# Build

Create a build directory outside the source code repo, run

```
cmake /path/to/hana_repo .
make -j8
```

