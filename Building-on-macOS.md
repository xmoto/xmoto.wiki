# Building xmoto on macOS

### Install dependencies with [Homebrew](https://brew.sh/)
```bash
brew install cmake \
    jpeg libpng gettext sdl sdl_mixer sdl_net sdl_ttf \
    bz2 curl libxml2 xz zlib
# optional
brew install libxdg-basedir ode lua
```

### Clone & build
```bash
git clone https://github.com/xmoto/xmoto
cd xmoto

mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(sysctl -n hw.ncpu)
```

### If you wish to create an app Bundle
**Note: You may need to run ``cpack`` as root on recent macOS versions, or it will fail due to dylib permissions**
```bash
cpack -G DragNDrop
```


## Cross-compilation
Cross-compiling on Linux with [osxcross](https://github.com/tpoechtrager/osxcross) should work,
but packaging/Bundle creation is not possible.


