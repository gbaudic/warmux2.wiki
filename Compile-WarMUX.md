WarMUX works on Linux, FreeBSD, OpenBSD, NetBSD, PowerPC and Windows.

It is reported to build on the following architectures: alpha, amd64, arm, hppa, i386, ia64, mipsel, powerpc, s390 and sparc

To compile it, first download source code. You have two choices:

   * Stable release on the Releases page (which may no longer compile by now on modern systems... you may have to backport some of the fixes from the master branch)
   * Development version using Git

If you are using Windows, please see either the deprecated [Compile WarMUX on Windows page](https://web.archive.org/web/20120513124211/http://www.wormux.org/phpboost/wiki/compilation-using-mingw-native-and-cross-compilation) or the current but in progress [Compile WarMUX on Windows](Compile-WarMUX-on-Windows) covering both MSYS2 and MSVC.

Note that the CI environment on GitHub uses both Linux and MSYS2 toolchains, you can therefore use the pipeline definitions for reference and/or inspiration for your own setup. 

## Dependencies

### Generic dependencies

These dependencies are common to all C++ projects:

  * GNU make
  * GNU g++
  * cmake
  * gettext
  * gdb

### WarMUX dependencies

  *  libxml2 (debian: libxml2-dev)
  *  SDL2 (debian: libsdl2-dev)
  *  SDL2 Image (debian: libsdl2-image-dev)
      *  depends on libjpeg
      *  depends on libpng
  *  SDL2 Mixer (debian: libsdl2-mixer-dev)
      *  depends on libogg
      *  depends on libvorbis and libvorbisfile
  *  SDL2 TTF (debian: libsdl2-ttf-dev)
      *  depends on libfreetype
  *  SDL2_gfx (debian: libsdl2-gfx-dev)
  *  SDL2_net (debian: libsdl2-net-dev)
  *  curl (debian: libcurl4-openssl-dev)
  *  Fribidi (optional, debian: libfribidi-dev)

### Git version dependencies

If you get the source code using Git and wish to use the autotools toolchain, you will also need:

  *  autoconf
  *  autoconf-archive
  *  automake
  *  aclocal
  *  autoheader

## Compilation

### Stable version

If you use the stable version of source code:

  *  Extract archive
  *  From the trunk subdirectory, type following commands to use the autotools-based toolchain:

    ./configure
    make -j4
    sudo make install # or su -c "make install"

  *  Alternatively, to use the CMake-based toolchain:

    mkdir ../build
    cd ../build
    cmake ../trunk
    make -j4
    sudo make install

### Git version

If you use Git version, we will assume you want to modify or study WarMUX source code.

Type the following command in the WarMUX directory (trunk):

    ./autogen.sh
    ./configure --enable-debug
    make

With the CMake toolchain:

    cmake .  # You can also do a (recommended) out-of-source build, see above
    make VERBOSE=1
    sudo make install
     
Then instead of installing the game, you can set the data path:

    export WARMUX_DATADIR=./data
    export WARMUX_FONT_PATH=./data/font/DejaVuSans.ttf

You can also add these commands in your ".bashrc" file.
Finally, you can run the game directly or from gdb

    trunk/src/warmux

    gdb trunk/src/warmux

If instead you used the CMake toolchain, no variable export is needed, the previous two commands can be replaced respectively by:

    make run
    make debug

## Configuration

Some interesting `./configure` options

  *  `./configure --help`: Display configure help
  *  `./configure --enable-debug`: Enable all debug things (assertions, compile including symbols and file name, etc.), useful to debug Warmux
  *  `./configure --enable-logging`: Enable logging
  *  `./configure --enable-servers`: Enable compilation of the server part
  *  `./configure --enable-fribidi`: Enable Fribidi
  *  `./configure --prefix=/usr`: Install WarMUX in `/usr` instead of `/usr/local`
      *  copy binary in `/usr/bin`
      *  copy data in `/usr/share/games/warmux`
      *  copy locales in `/usr/share/locale`
  *  `./configure --with-datadir-name=warmux`: Use old config (don't use games sub-directory)
      *  copy binary in `/usr/local/bin`
      *  copy data in `/usr/local/share/warmux`
      *  copy locales in `/usr/local/share/locale`
  *  `./configure --bindir /usr/local/games`: Copy warmux binary in `/usr/local/games` instead of `$PREFIX/bin`
  *  `./configure --with-font-path=./data/font/DejaVuSans.ttf`: Set path to the ttf font used by WarMUX, maybe if stored in a subdirectory.

For cmake, the equivalents are (no 1-to-1 mapping):

  * enable-debug: configure `CMAKE_BUILD_TYPE` to be Debug or RelWithDebInfo
  * enable-logging: goes together with debug
  * enable servers: pass option `-DENABLE_SERVERS=ON` (already ON by default) to the cmake command
  * enable fribidi: pass option `-DENABLE_FRIBIDI=ON` (already ON by default) to the cmake command

## Troubles

### Troubles with SDL_gfx directories ?

If you see this message during ./configure step:

    checking for SDL_rotozoom.h... no
    configure: error: SDL_gfx library headers are missing

You can use following command:

    $ ./configure --with-sdl-gfx-prefix=/usr/local

And, if you get another error message when you try to run WarMUX:

    warmux: error while loading shared libraries:
    libSDL_gfx.so.13: cannot open shared object file: No such file or directory

You can use following command:

    LD_LIBRARY_PATH=/usr/local/lib ./warmux

Better solution: install SDL_gfx in /usr instead of /usr/local ;-)

### New files are not compiled

If you modify WarMUX and add cpp files in source code, you will need to :

  *  Add a line in src/Makefile.am (see existing line for syntax)
  *  Run ./autogen.sh, ./configure once again. If you don't use Gitversion, you will not have "./autogen.sh" file : in this case, you must use the Git version to regenerate your "configure" file.

CMake uses globbing instead so there should be nothing to change.