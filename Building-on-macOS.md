# Building on macOS

These instructions are for _macOS 11.0 and newer_. Older versions may work, but no support is provided.

### Install dependencies with [Homebrew](https://brew.sh/)

```bash
brew install cmake \
    libjpeg-turbo libpng gettext curl \
    sdl2 sdl2_mixer sdl2_net sdl2_ttf

# optional
brew install bzip2 libxdg-basedir lua zlib
```

### Clone
```bash
git clone https://github.com/xmoto/xmoto
cd xmoto

mkdir build && cd build
```

### Build (application bundle, recommended)
```bash 
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_MACOS_BUNDLE=ON ..
make -j$(sysctl -n hw.ncpu)

# Note that you may need to run this as root on recent
# macOS versions because of .dylib permissions
cpack -G DragNDrop
```

### Build (system-wide installation)
```bash 
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(sysctl -n hw.ncpu)
make install
```

## Cross-compilation
Cross-compiling on Linux with [osxcross](https://github.com/tpoechtrager/osxcross) should work,
but packaging/Bundle creation is not possible.


