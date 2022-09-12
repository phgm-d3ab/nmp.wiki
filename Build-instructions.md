Building this library should be easy and straightforward as it is just one .c file and a header. 
Dependencies are:
 * recent Linux kernel: 6.0 and above
 * recent version of [liburing](https://github.com/axboe/liburing) (probably available in repositories of any popular distro)
 * openssl

If using CMake the minimal config looks something like this:
```cmake
cmake_minimum_required(VERSION 3.0)
project(buildroot C)

add_subdirectory(nmp)
```

