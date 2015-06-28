I have been looking for a lightweight audio player that works well on a KDE4 desktop. _juk_ (git 2015-apr-12) looks like a good starting point feature-wise, but after using it for a few weeks, some things need fixing:

- I don't want my audio player sending information to the internet without my permission. A debugger shows socket activity related to song lyrics every time a new song starts playing, even when the lyrics pane is not visible.
- while playing audio, the juk process leaks 1 to 2 MByte of memory every minute. valgrind shows me that the biggest leaks are coming from the phonon_gstreamer backend (v4.6.2).
- juk takes ~25 seconds to create its system tray icon on a desktop directly using ALSA sound (i.e. pulse audio is disabled) but is quick if pulse audio is active.
- juk doesn't detect any of my album covers that exist as separate .jpg files, even if I give them juk's preferred file name ("cover.jpg").
- the cover manager dialog is not convenient to use; it seems to me that the entire dialog  should not even exist.
- 99% of my music collection is read-only, so it's wasteful that juk wants to access every single song file in my collection at startup.
- who thought it was a good idea to prevent the GUI from drawing while building the initial database? It takes more than a minute on my system, making it appear that the application has locked up. Ever hear of a modal dialog telling the user what's going on?

---
Last updated: 2015-jun-28
