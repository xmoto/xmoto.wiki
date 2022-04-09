```bash
# clone the repo
git clone https://github.com/xmoto/xmoto
cd xmoto

# build it
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make # -j<n> where <n> is the number of threads to use

# install
make install
```

## Dependencies
### Arch Linux
```bash
cmake curl gettext libjpeg libpng libxml2 sqlite zlib sdl sdl_mixer sdl_net sdl_ttf libgl glu
# Optional:
xz bzip2 libxdg-basedir ode
```

### Fedora
```bash
cmake curl zlib sqlite libjpeg-turbo libpng libxml2
libcurl-devel zlib-devel sqlite-devel libjpeg-turbo-devel libpng-devel libxml2-devel mesa-libGLU-devel
SDL SDL_mixer SDL_net SDL_ttf SDL-devel SDL_mixer-devel SDL_net-devel SDL_ttf-devel
```


### Debian
```bash
cmake libcurl4 libsqlite3-0 zlib1g libjpeg62-turbo libpng16-16 libxml2 gettext
libsdl1.2debian libsdl-mixer1.2 libsdl-net1.2 libsdl-ttf2.0-0

libcurl4-openssl-dev libsqlite3-dev zlib1g-dev libjpeg-dev
libpng-dev libxml2-dev libgl1-mesa-dev
libsdl1.2-dev libsdl-mixer1.2-dev libsdl-net1.2-dev libsdl-ttf2.0-dev

# Optional:
libxdg-basedir libxdg-basedir-dev bzip2 libbz2-dev liblzma5 liblzma-dev ode libode-dev
```



### Ubuntu
```bash
cmake
libsqlite3-0 libjpeg62 liblua5.3-0
zlib1g libpng16-16 libglu1-mesa libcurl4 libxml2 gettext
libsdl1.2debian libsdl-mixer1.2 libsdl-ttf2.0-0 libsdl-net1.2
libgl1-mesa-glx # or libgl1-mesa-dri

libsqlite3-dev libjpeg62-dev liblua5.3-dev
zlib1g-dev libpng-dev libglu1-mesa-dev libcurl4-openssl-dev libxml2-dev
libsdl1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsdl-net1.2-dev
libgl1-mesa-dev

# Optional:
libxdg-basedir1 libxdg-basedir-dev libbz2-1.0 libbz2-dev liblzma5 liblzma-dev ode libode-dev
```