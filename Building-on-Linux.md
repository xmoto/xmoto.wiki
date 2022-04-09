**_Note:_**
As of now, it is not recommended to build using your distribution's `ode`, as newer versions tend to break the game's physics.
To ensure a build with the good version that is included in the repository, pass this flag to `cmake`:
```bash
cmake -DPREFER_SYSTEM_ODE=OFF ...
```

## Instructions
```bash
# Clone the repo
git clone https://github.com/xmoto/xmoto
cd xmoto

# Build it
#
# Note: If you wish to install to a custom path (e.g. for development), use:
# -DCMAKE_INSTALL_PREFIX=/some/path
# And when running the game, set the `XDG_DATA_DIRS` env variable (note the trailing `/`):
# XDG_DATA_DIRS=/some/path/share/ src/xmoto

mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j"$(nproc)" # or -jN where N is the number of threads to use

# Install
make install
```





## Dependencies
If these appear out of date, please open an [issue](../../issues)

### Arch Linux
```bash
sudo pacman -S cmake curl gettext libjpeg libpng libxml2 sqlite zlib sdl sdl_mixer sdl_net sdl_ttf libgl glu
# Optional:
sudo pacman -S xz bzip2 libxdg-basedir ode
```

### Fedora
```bash
sudo dnf install \
         cmake curl zlib sqlite libjpeg-turbo libpng libxml2 libcurl-devel zlib-devel \
         sqlite-devel libjpeg-turbo-devel libpng-devel libxml2-devel mesa-libGLU-devel \
         SDL SDL_mixer SDL_net SDL_ttf SDL-devel SDL_mixer-devel SDL_net-devel SDL_ttf-devel
```


### Debian
```bash
sudo apt install \
    cmake libcurl4 libsqlite3-0 zlib1g libjpeg62-turbo libpng16-16 libxml2 gettext \
    libsdl1.2debian libsdl-mixer1.2 libsdl-net1.2 libsdl-ttf2.0-0 \
    libcurl4-openssl-dev libsqlite3-dev zlib1g-dev libjpeg-dev \
    libpng-dev libxml2-dev libgl1-mesa-dev \
libsdl1.2-dev libsdl-mixer1.2-dev libsdl-net1.2-dev libsdl-ttf2.0-dev

# Optional:
sudo apt install libxdg-basedir libxdg-basedir-dev bzip2 libbz2-dev liblzma5 liblzma-dev ode libode-dev
```


### Ubuntu
```bash
sudo apt install \
        cmake libsqlite3-0 libjpeg62 liblua5.3-0 \
        zlib1g libpng16-16 libglu1-mesa libcurl4 libxml2 gettext \
        libsdl1.2debian libsdl-mixer1.2 libsdl-ttf2.0-0 libsdl-net1.2 \
        libgl1-mesa-dri \
        libsqlite3-dev libjpeg62-dev liblua5.3-dev \
        zlib1g-dev libpng-dev libglu1-mesa-dev libcurl4-openssl-dev libxml2-dev \
        libsdl1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsdl-net1.2-dev \
        libgl1-mesa-dev

# Optional:
sudo apt install libxdg-basedir1 libxdg-basedir-dev libbz2-1.0 libbz2-dev liblzma5 liblzma-dev ode libode-dev
```

