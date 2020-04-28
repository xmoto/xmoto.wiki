# Building with MSYS2

__This section covers building xmoto on Windows with [MSYS2](https://www.msys2.org/)__

_Note: Only 32-bit is covered here; if you want to try building a 64-bit version,
substitute i686 with x86_64_

## 1. Install required tools and dependencies
```bash
# update the package list & all installed packages
pacman -Syu

# install the tools & dependencies
pacman -S mingw-w64-i686-{gcc,cmake} make git
pacman -S mingw-w64-i686-{curl,libpng,openjpeg,zlib,libxml2,sqlite3,SDL,SDL_mixer,SDL_net,SDL_ttf}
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
```

