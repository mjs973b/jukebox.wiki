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
working with all the above types of playlist. This class is easily confused
with `CollectionList`; both really should have better names.

##App Caches
Juk uses two files to store playlist info between program runs. The Playlist
Cache is named 'playlists'. The Collection List Cache is named 'cache'. These
files are created in $HOME/.kde/share/apps/juk/. The caches serve two purposes:
to make the app start up faster, and to store the content of a playlist that
has no .m3u filename.

###Playlists Cache
The 'playlists' cache has one record for each playlist in the left panel, except 
for 'Collection List' which is handled as a special case. The fields in a record 
depend on the type of playlist:

The data fields for a Normal Playlist record are:
- playlist name
- absolute filename (*.m3u)
- list of abs. track file names (*.mp3, etc.)
- sort column id

The data fields for a Search Playlist record are:
- playlist name
- search pattern
- sort column id

The data fields for a Folder Playlist record are:
- playlist name
- folder path
- sort column id

The data fields for a Upcoming Playlist record are:
- abs. track filename 
- sort column id

The data fields for a History Playlist record are:
- abs. track filename
- timestamp when last played
- sort column id

###Collection List Cache
The 'cache' cache hold data from `CollectionList`, and has one record for each 
track stored in this playlist. The fields are:
- abs. file name (*.mp3, etc.)
- title
- artist
- album
- track num
- year
- comment
- bitrate
- track duration (formatted mm:ss)
- track duration (as integer seconds)
- file's last modified timestamp

---
[Home](https://github.com/mjs973b/jukebox/wiki/Home)

