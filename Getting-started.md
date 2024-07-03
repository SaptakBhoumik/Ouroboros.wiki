# Installation Guide

## Dependencies
You need the following libraries:-
* [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS)
* [OpenMP](https://www.openmp.org/)

You need the following build tools
* Clang++/g++
* [Meson](https://mesonbuild.com/)
* [Ninja](https://ninja-build.org/)

## Setting up the build environment
### Cloning the library
```sh
git clone https://github.com/SaptakBhoumik/Ouroboros.git
cd Ouroboros
```
### Debug mode

```sh
meson builddir
cd builddir
```

### Release mode 

```sh
meson --buildtype=release dist
cd dist
```
## Build it

```sh
ninja
```
## Install it

You will have to use sudo if on Linux
```sh
ninja install
```

## Linking the library with your project

```sh
clang++ <file.cpp> -louroboros -std=c++20 -fopenmp
```

## For contributors

Modify the ``test_tensor.cpp`` file to test your changes and then build it using ``ninja`` and test the changes you made using
```sh
./test_tensor.elf
```

## Advanced

By default, few operators(like +,-,* etc) don't do error checking to enable it add the following like to "include/macros.hpp" before installing

```cpp
#define __OUROBOROS_CHECK__
```
You can also modify the value of ``__MIN__COUNT__FOR__THREAD__`` macro in the same file to set the minimum no of loops necessary before we start using multithreading in certain parts of the library. For example we do something like this in multithreading:-
```cpp
if(count<=__MIN__COUNT__FOR__THREAD__){
    for(size_t i=0;i<count;++i){
           /*Do something*/
    }
}
else{
    #pragma omp parallel for
    for(size_t i=0;i<count;++i){
           /*Do something*/
    }
}
```
You can change the default value __MIN__COUNT__FOR__THREAD__ if you want. In most multithreaded functions, you can set the minimum no of loops needed and thread count as separated template argument which will be discussed later

Note:- You must modify the ``macro.hpp`` file before building and installing the project

