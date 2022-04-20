The one requirement to build this is to have dependencies available in your build root. If using CMake the minimal config looks something like this:
```cmake
cmake_minimum_required(VERSION 3.0)
project(buildroot C)

add_subdirectory(chacha20_poly1305)
add_subdirectory(curve25519-donna)
add_subdirectory(blake2)
include_directories(udbg)

add_subdirectory(nmp)
```

