##Suse Packages you need to build jukebox
- git
- make
- cmake
- gcc-c++ (version 4.7 on my machine)
- gettext-tools
- intltool
- libtag-devel
- libtunepimp-devel
- libqt4-devel
- libkde4-devel

Note: this list may be incomplete; email me

##Download and Build jukebox on linux

    mkdir $HOME/devel
    cd $HOME/devel
    git clone https://github.com/mjs973b/jukebox.git jukebox.git
    mkdir build
    cd build
    # show the KDE4 prefix value needed for cmake command
    kde4-config --prefix
    cmake -DCMAKE_INSTALL_PREFIX=/usr ../jukebox.git
    make
    # this command will create /usr/bin/jukebox
    sudo make install

Note1: the 'make install' command must be run at least once. It copies User
Interface files and icons to the /usr directories where KDE4 wants them.

Note2: make sure you do not run juk and jukebox at the same time.  For now, 
there is a good chance that you'll corrupt the files in 
$HOME/.kde4/share/apps/juk/ if both programs run simultaneously.
Quitting one then starting the other should be fine.

Note3: tested with Suse 12.3, KDE 4.10.5

---
[Home](https://github.com/mjs973b/jukebox/wiki/Home)
