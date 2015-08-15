Brief thoughts and comments about my fork of Juk music player.

##2015-jun-28
Working with the git version of Juk as of 2015-apr-12, I notice some things
that need fixing:

- I don't want my audio player sending information to the internet without my
permission. A debugger shows socket activity related to song lyrics every
time a new song starts playing, even when the lyrics pane is not visible.
- while playing audio, the juk process leaks 1 to 2 MByte of memory every
minute. valgrind shows me that the biggest leaks are coming from the
phonon_gstreamer backend (v4.6.2).
- juk takes ~25 seconds to create its system tray icon on a desktop directly
using ALSA sound (i.e. pulse audio is disabled) but is quick if pulse audio
is active.
- juk doesn't detect any of my album covers that exist as separate .jpg files,
even if I give them juk's preferred file name ("cover.jpg").
- the cover manager dialog is not convenient to use; it seems to me that the
entire dialog  should not even exist.
- 99% of my music collection is read-only, so it's wasteful that juk wants to
access every single song file in my collection at startup.
- who thought it was a good idea to prevent the GUI from drawing while building
the initial database? It takes more than a minute on my system, making it
appear that the application has locked up. Ever hear of a modal dialog to
tell the user what's going on?

##2015-aug-08
I've been working on various bug fixes, and have begun to push them to this
project's public [git repository](https://github.com/mjs973b/jukebox).

- improve the (visual) look of the Cover column in the track list.
- fix: detect album covers which exist as standalone jpg image files.
- fix: reliably save the app settings to the KDE config file.
- workaround: eliminate long startup delay caused by SystemTray class.

##2015-aug-12
- change default LyricsWidget behavior to 'not shown'. It was annoying that
it kept being enabled after I deleted the app config.
- change the executable name to 'jukebox' so it can be installed at same
time as original juk.

##2015-aug-15
- add some package dependency info to the "Build" page on wiki.
- create a "Developers" page on wiki, describe the app class structure.

---
[Home](Home)

