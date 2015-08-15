This page is intended for developers interested in working on the code.
Here is an overview of the structure of the jukebox (and juk) program 
source code. The app is written in C++, and makes extensive use of the Qt4 
and KDE4 libraries.

##Program Class Structure

The top level is main(), which uses the KApplication and Juk classes.

The next level is the Juk class which implements the main GUI window.
It inherits from KXmlGuiWindow. Juk in turn uses the PlaylistSplitter 
and PlayerManager classes to do much of its work.

The PlaylistSplitter class implements most of the visible client area. 
It uses the PlaylistBox, SearchWidget, NowPlaying, Playlist, TagEditor
and LyricsWidget classes to create different regions of the client
area.

The row of player buttons and track progress bar just under the
menu bar are handled by the PlayerManager class. The volume button on
the right is implemented by the VolumePopupButton class.

The tall panel on the left with one icon per playlist (in default view) is
implemented by the PlaylistBox class.

The table of track info in the center is implemented by the Playlist
class.

The (sometimes not visible) panel which shows the lyrics for the current 
track is implemented by LyricsWidget class.

---
[Home](Home)
