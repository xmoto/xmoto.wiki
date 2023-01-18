### Install dependencies

```bash
doas pkg install \
    cmake curl gettext jpeg-turbo png libxml2 sqlite3 \
    sdl2 sdl2_mixer sdl2_ttf sdl2_net mesa-libs libGLU

# optional
doas pkg install bzip2 lzma libxdg-basedir lua53 # or lua51
```


### Clone & build
```bash
git clone https://github.com/xmoto/xmoto
cd xmoto

mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(sysctl -n hw.ncpu)

# install
make install
```
