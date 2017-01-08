**NOTE: The text below only applies to the git version of the program.  The last official release uses the old IPC interface.  MPRIS2 support will be built into the next release.**
 
MBMP registers an object and two interfaces on the DBus session bus to provide a software means of communication.  These interfaces are built in and you do not need to do anyting to enable them.  These interfaces implement the MPRIS2 D-Bus specification which intends to provide a common API for controlling media players.  Interfaces implemented are **org.mpris.MediaPlayer2** and **org.mpris.MediaPlayer2.Player**.

At the moment the only MPRIS client we know about is _playerctl_. It is also possible to use _dbus-send_ to control and query the media player. The documentation for the MPRIS2 specification is easy to find on the internet, and you should refer to that for basic controls (or use a utility such as _playerctl_).  You may also refer to the following page in the Arch Linux wiki which shows some additional _dbus-send_ commands and how to implement key bindings: https://wiki.archlinux.org/index.php/Spotify#D-Bus.  In each command just replace `spotify` with `mbmp` 

We have implemented several additional commands on the **org.mpris.MediaPlayer2.Player** interface.  Parsing output from dbus is at best tedious and these additional commands make it much simpler to query MBMP from scripts using _dbus-send_.  We have listed these additional dbus methods below. If there is some other query or control function you would like to see in the interface please open up an issue on it.  Example _dbus-send_ commands are at the bottom of this page.

### Custom Command DBus Hierachy
Service: `org.mpris.MediaPlayer2.mbmp`  
Interface: `org.mpris.MediaPlayer2.Player`  
Object Path: `/org/mpris/MediaPlayer2`

####Methods
* **string** getArtist()  
Returns the artist entry from the tags contained in the current item in the playlist.

* **string** getTitle()  
Returns the title entry from the tags contained in the current item in the playlist.

* **string** getTrack()  
Returns the track entry from the currently playing item.  Unlike the getTitle() method which reads from the playlist, this method returns the Track tag from the media stream (if there was one).  This could be different than the Title, particularly if listening to internet radio.

* **int32** getDurationInSeconds()  
Returns the duration of the current stream in seconds. 

* **int32** getPositionInSeconds()  
Returns the position in the current stream in seconds.

* **void** toggleConsumeMode()  
When set this will cause the playlist to remove the media entry from the playlist when it is finished playing.  Setting this will also disable Wrap Mode. Sending multiple times will toggle the mode between on and off.

* **void** toggleWrapMode()  
When set this will cause the playlist to wrap around the end.  This works at both the top and bottom of the playlist. Setting this will also disable Consume Mode. Sending multiple times will toggle the mode between on and off. To set or unset without toggling use the MPRIS2 LoopStatus property

* **void** toggleRandomMode()  
When set this will cause the playlist to process entries in a random fashion.  When not checked the playlist is processed in order. Sending multiple times will toggle the mode between on and off.  To set or unset without toggling use the MPRIS2 Shuffle property

* **void** toggleDetailMode()  
When set this will cause the playlist to display detail information about the current track.  Details are tag information and album art if it can be found. Sending multiple times will toggle the mode between on and off.


* **bool** isPaused()  
Returns true if MBMP is currently paused, false otherwise.

* **bool** isPlaying()  
Returns true if MBMP is currently playing, false otherwise.

* **bool** isStopped()  
Returns true if MBMP is currently stopped, false otherwise.

### Examples using dbus-send:
* If you wish to query the current stream for the title:  
`dbus-send --print-reply --session --dest=org.mpris.MediaPlayer2.mbmp /org/mpris/MediaPlayer2 org.mpris.MediaPlayer2.Player.getTitle`

* Query the stream for the artist and save the result to a BASH variable:  
`artist=$(dbus-send --print-reply=literal --session --dest=org.mpris.MediaPlayer2.mbmp /org/mpris/MediaPlayer2 org.mpris.MediaPlayer2.Player.getArtist)`

* To send a command to jump to the next item in the playlist:  
`dbus-send --print-reply --session --dest=org.mpris.MediaPlayer2.mbmp /org/mpris/MediaPlayer2 org.mpris.MediaPlayer2.Player.Next`
	

* For a working example of how these commands can be used in a script to pipe media output and allow basic controls with a right and left mouse click from the _i3bar_ refer to: https://github.com/andrew-bibb/dotfiles/blob/master/pseudohome/.config/i3status/i3_bar_1.sh