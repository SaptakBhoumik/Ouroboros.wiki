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

## For contributors

Modify the ``test_tensor.cpp`` file to test your changes and then build it using ``ninja`` and test the changes you made using
```sh
./test_tensor.elf
```
