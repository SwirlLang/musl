# Musl Static Builds
Musl static libraries built for Swirl.

## Requirements
- A C++ compiler with C++17 support (GCC, Clang, MSVC)
- make
- [Musl Sources](https://musl.libc.org/releases/musl-1.2.5.tar.gz)

## Building

### Linux
```bash
./configure \
            --prefix=$(pwd)/output \
            --disable-shared \
            --enable-static \
            --target=x86_64 \
            --enable-wrapper=no \
            --syslibdir=$(pwd)/output/lib \
            CC=clang \
            AR=ar \
            RANLIB=ranlib
```

### Build and Install
It will be installed in the output/lib folder in the project root
```bash
make -j$(nproc)
```
* Change the thread count [ -j12 ] based on your cpu
```bash
make install
```
