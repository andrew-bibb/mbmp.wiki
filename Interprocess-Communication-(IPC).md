_MBMP_ provides a DBus based means of communicating with it.  Using the IPC interface you may query the program about the currently playing media item and you may also control the player remotely.  Currently the query and control are somewhat limited, and actually we are looking for people to submit ideas as to what they would like to be able to do with the IPC interface.  If there is something you'd like to see in the interface please open up an issue on it.

At the moment there is no separate client to query or control _MBMP_ so if you wish to try it out using _dbus-send_ will be your best bet.  Example _dbus-send_ commands are at the bottom of this page.

### Agent DBus Hierachy
Service: `org.mbmp`  
Interface: `org.mbmp.IPC`  
Ojbect Path: `/agent`

####Methods

### Examples:
* If you wish to query the current stream for the uri:  
`dbus-send --print-reply --session --dest=org.mbmp /agent org.mbmp.IPC.getUri`

* Query the stream for the uri and save the result to a BASH variable:  
`uri=$(dbus-send --print-reply=literal --session --dest=org.mbmp /agent org.mbmp.IPC.getUri)`

* To send a command to jump to the next item in the playlist:  
`dbus-send --print-reply --session --dest=org.mbmp /agent org.mbmp.IPC.playlistNext`