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
    # this command will overwrite your original /usr/bin/juk
    sudo make install

Note: the 'make install' command must be run at least once. It copies UI 
files and icons to the directories where KDE4 wants them.
---
[Home](Home)