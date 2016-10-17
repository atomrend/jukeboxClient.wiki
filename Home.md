This is the GUI client for the jukebox. It is a FastCGI daemon that interfaces with Nginx to allow control of the jukebox through a web browser. The top section has buttons to play or pause songs, skip to the previous or next song, control the shuffle and repeatability of an album, and display the currently playing song's title, album, artist, and time.

It accesses the same playlist XML file used by the jukebox daemon. Communication with jukebox occurs through a unix domain socket.

I currently have not implemented a way to start playback at a specific song within the album. It just plays the entire album.