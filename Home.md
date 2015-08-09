This page contains commentary about my fork of the Juk Music Player.

##2015-apr-29
I've been looking for a lightweight audio player that works well on a KDE4
desktop. The KDE music player _JuK_ looks like a good starting point, in terms
of the features it has. I'm looking for an app to play and search music
locally, and don't much care about the internet-streaming capability. The JuK
project is not very active; there have not been many commits over the last
year. Here are a some useful JuK links:

- [Juk Overall Project Page](https://juk.kde.org/)
- [Juk Development Info](https://www.kde.org/applications/multimedia/juk/development) (includes link to git repository)
- [JuK bugzilla](https://bugs.kde.org/buglist.cgi?bug_status=__open__&content=juk&order=bug_id%20DESC&product=juk&query_based_on=&query_format=specific)

##2015-jun-28
Working with the git version as of 2015-apr-12, I notice some things that need
fixing:

- I don't want my audio player sending information to the internet without my permission. A debugger shows socket activity related to song lyrics every time a new song starts playing, even when the lyrics pane is not visible.
- while playing audio, the juk process leaks 1 to 2 MByte of memory every minute. valgrind shows me that the biggest leaks are coming from the phonon_gstreamer backend (v4.6.2).
- juk takes ~25 seconds to create its system tray icon on a desktop directly using ALSA sound (i.e. pulse audio is disabled) but is quick if pulse audio is active.
- juk doesn't detect any of my album covers that exist as separate .jpg files, even if I give them juk's preferred file name ("cover.jpg").
- the cover manager dialog is not convenient to use; it seems to me that the entire dialog  should not even exist.
- 99% of my music collection is read-only, so it's wasteful that juk wants to access every single song file in my collection at startup.
- who thought it was a good idea to prevent the GUI from drawing while building the initial database? It takes more than a minute on my system, making it appear that the application has locked up. Ever hear of a modal dialog to tell the user what's going on?

##2015-aug-08
I've been working on various bug fixes, and have begun to push them to this
project's public [git repository](https://github.com/mjs973b/jukebox).

