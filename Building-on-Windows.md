# Building with MSYS2

__This section covers building xmoto on Windows with [MSYS2](https://www.msys2.org/)__

_Note: Only 32-bit is covered here; if you want to try building a 64-bit version,
substitute i686 with x86_64_

After installing MSYS2, launch `MSYS2 MinGW 32-bit` (or `64-bit` if you're building a 64-bit binary)

## 1. Install required tools and dependencies
```bash
# update the package list & all installed packages
pacman -Syu

# install the tools & dependencies
pacman -S mingw-w64-i686-{gcc,cmake} make git
pacman -S mingw-w64-i686-{curl,libpng,libjpeg-turbo,zlib,libxml2,sqlite3,SDL2,SDL2_mixer,SDL2_net,SDL2_ttf}
```
## 2. Clone the repo
```bash
git clone https://github.com/xmoto/xmoto
cd xmoto
```

## 3. Build & install
```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -G 'MSYS Makefiles' ..
make -j"$(nproc)"
make install

# optional: Build an NSIS installer (or zip package)
cpack -G NSIS # (or ZIP)
```


# Cross-compiling from Linux with MXE

__This section covers cross-compiling xmoto for Windows with [MXE](https://mxe.cc/) from Linux__

_Note: Only 32-bit is covered here; if you want to try building a 64-bit version,
substitute i686 with x86_64_\
_Also, static builds are NOT supported! Do not expect it to build_

**Pre-requisites:**
- [MXE](https://mxe.cc/#tutorial) (Make sure to add it to your PATH)
- Optional: [Wine](https://www.winehq.org) (only needed if you do not have the Linux version of the game installed)

Before starting the process, make sure to choose the desired MXE build target(s).\
As per MXE's [instructions](https://mxe.cc/#tutorial-3), you can either specify `MXE_TARGETS` in MXE's ``settings.mk`` file:
```make
MXE_TARGETS := i686-w64-mingw32.shared
```
or pass it in when running ``make``:
```bash
make MXE_TARGETS='i686-w64-mingw32.shared' ...
```

## 1. Build the required tools and xmoto's dependencies:
```bash
make -j"$(nproc)" cc cmake curl libjpeg-turbo libpng zlib libxml2 sqlite gettext smpeg2 sdl2 sdl2_mixer sdl2_net sdl2_ttf
# optional: lzma bzip2
# for building an NSIS installer: nsis 
```
This may take a pretty long time depending on your machine.


## 2. Clone the repo
```bash
git clone https://github.com/xmoto/xmoto
cd xmoto
```

## 3. Build & install
```bash
mkdir build && cd build

# NOTE: Be sure to specify an install prefix, otherwise
#       everything will be installed under your MXE's target folder
# NOTE: If you *do not* have the Linux version of the game installed on the system,
#       change <packaging method> to "wine". Otherwise you can omit it entirely.
i686-w64-mingw32.shared-cmake \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=</some/path> 
    -DXMOTO_PACK=<packaging method> \
    ..

make -j"$(nproc)"
make install

# optional: Build an NSIS installer (or zip package)
i686-w64-mingw32.shared-cpack -G NSIS # (or ZIP)
```
