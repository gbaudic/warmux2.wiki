# MSVC

Current versions of Visual Studio can now use the CMake toolchain out-of-the-box.

## Build tools

  * Visual Studio (any edition - development is currently made with the 2026 Community edition), with C++ development workload and CMake installed
  * vcpkg (see https://learn.microsoft.com/en-us/vcpkg/get_started/get-started-vs)
  * NSIS to build the installer

The required libraries are the same as on Linux. 

**Note**: the vcpkg gettext packages install the libraries, not the binaries, but WarMUX needs them too. To workaround this, 

  * perform a first build from Visual Studio. This will eventually fail because it will not find the required gettext binaries.
  * grab the precompiled binaries for Windows as indicated [here](https://www.gnu.org/software/gettext/). Both shared and static versions should work. Pick the "Files" one since vcpkg already provides us with the libraries. 
  * Unzip the archive in the `trunk\out\vcpkg_installed\x64-windows` directory so that the binaries end up in the existing `bin` folder along with all the DLLs.
  * Refresh the CMake build in Visual Studio, it should succeed. 

# MSYS2

The build has been confirmed to work on the UCRT64 environment with CMake. The other ones are not tested.

## Prerequisites

Same as on Linux, the corresponding package names are:

Build tools
  * `mingw-w64-ucrt-x86_64-git` 
  * `mingw-w64-ucrt-x86_64-ninja` 
  * `mingw-w64-ucrt-x86_64-gettext-tools` 
  * `mingw-w64-ucrt-x86_64-toolchain` 
  * `mingw-w64-ucrt-x86_64-cmake` 
  * `mingw-w64-ucrt-x86_64-make` 

Actual dependencies
  * `mingw-w64-ucrt-x86_64-libxml2` 
  * `mingw-w64-ucrt-x86_64-SDL2_mixer` 
  * `mingw-w64-ucrt-x86_64-SDL2_image` 
  * `mingw-w64-ucrt-x86_64-SDL2` 
  * `mingw-w64-ucrt-x86_64-SDL2_net` 
  * `mingw-w64-ucrt-x86_64-SDL2_gfx` 
  * `mingw-w64-ucrt-x86_64-SDL2_ttf` 
  * `mingw-w64-ucrt-x86_64-fribidi` 
  * `mingw-w64-ucrt-x86_64-curl-winssl`

See [the official documentation](https://www.msys2.org/docs/package-management/) for install instructions if necessary.
The build commands are then exactly the same as on Linux. 