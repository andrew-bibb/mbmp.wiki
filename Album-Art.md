## Introduction
Starting with the 2016.01.02 release **MusicBrainz** and the **CoverArtArchive** can be used by the program to provide tracklist data for Audio CD's and cover art.  Art is displayed in the Playlist when the _details_ checkbox is checked.  This feature to go out on the internet to look for data may be disabled from _Settings_ by placing a check in the _Disable Internet_ checkbox.

### Audio CD's
When playing an audio CD Gstreamer will return a **MusicBrainz** fingerprint of the CD contents.  A check is then made to see if the CD data has already been downloaded, and if not the fingerprint is used to query the **MusicBrainz** database.  If the query succeeds or if we already have the data the playlist entries are changed from generic (Track 1, Track 2, etc) to the actual song titles and additional track data is added to the playlist entry.  This data is available in the details pane or the tooltip popups.

Next a check is made to see if we have the CD cover art saved locally, and if found it is displayed in the details section of the Playlist.  If not found a query is sent to **coverartarchive.org**. If the query succeeds the artwork is saved to disk and displayed in the details section of the Playlist.

### Media Files
When a media file is played all tag information comes from the media file.  **Musizbrainz** is not queried for any of this.

Album art is searched for in this order:    

1)  Inside the media tag itself.

2)  The directory containing the media file is searched for any file with these extensions: jpg, png, gif, jpeg, .bmp.  The first such file found is displayed as the album art.  This is commonly used for music libraries organized by album.  Each album directory would contain one media file for each track on the album and a single image file containing the album art.

3)  Inside $XDG_DATA_HOME/mbmp/artwork. Searches are based on information contained in the media tag.  Preference is given to the **musizbrainz-albumid** tag, fallback is the **album** tag.

4)  If the **album** and **artist** tags can be read from the media file a query using this data is sent to **albumartarchive.org**.  If the query succeeds the artwork is saved to disk for future use and displayed in the details portion of the Playlist.

### Location of Data Files
Downloaded data is saved in the ./mbmp directory under $XDG_DATA_HOME, which defaults to ~/.local/share/mbmp.  Inside ./mbmp there are separate directories for the CD metadata and for the artwork.