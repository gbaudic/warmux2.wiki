## Compile the development version from the source

The first thing to do is to install git, gettext-dev, g++ and autoconf-1.9

Then you can install WarMUX dependencies : libsdl1.2-dev libsdl-gfx1.2-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-net1.2-dev libsdl-ttf2.0-dev libcurl3-dev libfribidi-dev

In Ubuntu and Debian, when WarMUX was still available as a pre-built package, dependencies could be easily installed with

    sudo apt-get build-dep warmux

or alternatively

    sudo apt-get build-dep wormux
 
Once all those packages are installed, you can download the sources and compile WarMUX with these commands.

``` 
git clone https://github.com/gbaudic/warmux2 warmux
cd warmux/trunk
./autogen.sh
./configure --enable-debug
make
sudo make install
```

If you want to run WarMUX from the source directory (without running make install), add (in ~/.bashrc):

    export WARMUX_DATADIR=~/<path-to-WarMUX-checkout>/data/
    export WARMUX_LOCALEDIR=~/<path-to-WarMUX-checkout>/po/
    export WARMUX_FONT_PATH=~/<path-to-WarMUX-checkout>/data/font/DejaVuSans.ttf

Or simply run from the WarMUX directory

    make run

Or (if you want to run in gdb)

    make debug

## Subversion / Git commands

Usual commands for developers:

  *  git pull: Upgrade local repository
  *  git diff file.cpp: Show differences on a file since last commit
  *  svn diff -r 100 file.cpp: Show differences from version 100 to current version of a file
  *  git status: Show changed files, files not in repository, etc.

Other commands:

  *  svn rm file: Remove file
  *  git add file: Add file
  *  git checkout -- file: Revert file
  *  git log file: Show each changes on a file
  *  git blame file: Comment a file with the author of each line!

## WarMUX repository

  * community_maps: contributed maps
  * community_skins: contributed skins
  * data-src: Source-files (eg. xcf or svg) for graphics used in the game
  * screenshots: a sneak peek into what the game looked like
  * trunk: Last development trunk of WarMUX
  * extramaps: directory containg our extramaps-package
  * uml: UML-diagrams of WarMUX' classes.
  * wallpapers: some artwork

## External links

  * [Browse WarMUX source code](https://github.com/gbaudic/warmux2/)
  * [Git](https://git-scm.org)
