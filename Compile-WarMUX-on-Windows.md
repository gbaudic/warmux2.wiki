# MSVC

Current versions of Visual Studio can now use the CMake toolchain out-of-the-box.

## Prerequisites

### Build tools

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

Not tried yet -- the instructions should be very close to the ones for a real Linux system. 