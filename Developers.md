This page is intended for developers interested in working on the code.
Here is an overview of the structure of the jukebox (and juk) program 
source code. The app is written in C++, and makes extensive use of the Qt4 
and KDE4 libraries.

##Program Class Structure

The top level is main(), which uses the `KApplication` and `Juk` classes.

The next level is the `Juk` class which implements the main GUI window.
It inherits from `KXmlGuiWindow`. `Juk` in turn uses the `PlaylistSplitter` 
and `PlayerManager` classes to do much of its work.

The `PlaylistSplitter` class implements most of the visible client area. 
It uses the `PlaylistBox`, `SearchWidget`, `NowPlaying`, `Playlist`, `TagEditor`
and `LyricsWidget` classes to create different regions of the client
area.

The row of player buttons and track progress bar just under the
menu bar are handled by the `PlayerManager` class. The volume button on
the right is implemented by the `VolumePopupButton `class. The track position
slider is handled by the `TimeSlider` and `TrackPositionAction` classes.

The tall panel on the left with one icon per playlist (in default view) is
implemented by the `PlaylistBox` class.

The table of track info in the center is implemented by the `Playlist`
class. It has one audio file per table row. The row is implemented by
the `PlaylistItem` class, which holds the track metadata.

The (sometimes not visible) panel which shows the lyrics for the current 
track is implemented by `LyricsWidget` class.

There are several specialized types of `Playlist` classes used by this
app. The following classes extend `Playlist`:

- `CollectionList` - a list of all the songs in a set of user-specified directory trees. This is the default music library.
- `DynamicPlaylist` - a temporary union of one or more `Playlist` objects. Used by `SearchPlaylist`.
- `FolderPlaylist` - consists of all songs present in a user-specified directory.
- `HistoryPlaylist` - a list of the songs recently played.
- `SearchPlaylist` - all songs from CollectionList which match a user-specified search query; it is recalculated when CollectionList changes.
- `UpcomingPlaylist` - a temporary list assembled by the user. It's icon is Labeled "Play Queue" in the GUI.

And finally, `PlaylistCollection` is a chaotic set of utility methods for 
working with all the above types of playlist. This class probably could 
have been named more clearly.

---
[Home](https://github.com/mjs973b/jukebox/wiki/Home)

