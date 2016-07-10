MBMP registers an object on the DBus session bus to provide a software means of communication.  The interface is built in and you do not need to do anyting to enable it.  Using the IPC interface you may query the program about the currently playing media and you may also control the player remotely.  Currently the query and control functions are somewhat limited in scope, and actually we are looking for people to submit ideas as to what they would like to be able to do with the IPC interface.  If there is something you'd like to see in the interface please open up an issue on it.

At the moment there is no separate client to query or control MBMP, so if you wish to try it out using _dbus-send_ will be your best bet.  Example _dbus-send_ commands are at the bottom of this page.

### DBus Hierachy
Service: `org.mbmp`  
Interface: `org.mbmp.IPC`  
Object Path: `/agent`

####Methods
* **void** stopPlayer()  
Will stop the player.

* **void** playPause()  
Will toggle between play and pause.

* **void** playlistNext()  
Will jump to the next item in the playlist.

* **void** playlistBack()  
Will jump to the previous item in the playlist.

* **void** toggleWrapMode()  
When set this will cause the playlist to loop back to the beginning when it finishes playing the last entry in the list.  Setting this will also disable Consume Mode. Sending multiple times will toggle the mode between on and off.

* **void** toggleConsumeMode()  
When set this will cause the playlist to remove the media entry from the playlist when it is finished playing.  Setting this will also disable Wrap Mode. Sending multiple times will toggle the mode between on and off.

* **void** toggleRandomMode()  
When set this will cause the playlist select entries at random. Sending multiple times will toggle the mode between on and off.

* **int32** getSequence()  
Will return the sequence number of the currently playing item. Sequence numbers are typically the track number on the original album or CD.  A negative sequence number means that there was no corresponding value in the tags for the media.  

* **string** getUri()  
Returns the uri of the currently playing item.  This is typically the file path and name.

* **string** getArtist()  
Returns the artist entry from the tags contained in the current item in the playlist.

* **string** getTitle()  
Returns the title entry from the tags contained in the current item in the playlist.

* **string** getTrack()  
Returns the track entry from the currently playing item.  Unlike the getTitle() method which reads from the playlist, this method returns the Track tag from the media stream (if there was one).  This could be different than the Title, particularly if listening to internet radio. 

* **int32** getDuration()  
Returns the duration of the current stream in seconds.

* **dict** getProperties()
Returns a dict containing all properties for the currently playing item.

* **int32** getState()
Returns an integer representing the state the GStreamer playbin element is in.  Integers are the GStreamer GstState enum.

* **bool** isPlaying()  
Returns true if MBMP is currently playing, false otherwise.

* **bool** isPaused()  
Returns true if MBMP is currently paused, false otherwise.

####Signals
* **dict** trackChanged()  
Signal is sent whenever a new playlist item starts playing.  The dict contains all properties which can be retrieved from the new item. 

* **int32** stateChanged()  
Signal is sent whenever the MBMP playbin element changes state.  The int represents the state as a GStreamer GstState enum.

####Properties
* **int32** sequence (readonly)  
Sequence or track number on the original album or CD.

* **string** uri (readonly)  
The uri of the currently playing item.  This is typically the file path and name.

* **string** artist (readonly)  
The artist entry from the tags contained in the currently playing item.

* **string** title (readonly)  
The title entry from the tags contained in the currently playing item.

* **string** track (readonly)  
The track entry from the tags contained in the currently playing item.

* **int32** duration (readonly)  
The duration of the current stream in seconds.

* **int32** state (readonly)  
The current state of the MBMP playbin element. The int represents the state as a GStreamer GstState enum.

### Examples:
* If you wish to query the current stream for the uri:  
`dbus-send --print-reply --session --dest=org.mbmp /agent org.mbmp.IPC.getUri`

* Query the stream for the uri and save the result to a BASH variable:  
`uri=$(dbus-send --print-reply=literal --session --dest=org.mbmp /agent org.mbmp.IPC.getUri)`

* To send a command to jump to the next item in the playlist:  
`dbus-send --print-reply --session --dest=org.mbmp /agent org.mbmp.IPC.playlistNext`