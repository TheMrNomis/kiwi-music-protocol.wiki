This page gives a complete documentation of the messages composing the protocol.

WARNING: the protocol is still in its early stages. Therefore, there might be some changes between the protocol now, and the final protocol.

#server status
##player-status (#0x00)
###description
The `player-status` command represents the current status of the music player. It allows the client to be aware of the current song, the time spend since the beginning of the song, and the state of the player.
###parameters
* playerState (8-bit unsigned integer) : a mask containing the information about the player state
    - bit 0 (LSD) : 1 if the server is in "play" mode, 0 if "pause"
    - bit 1 : 1 if the server shuffles between songs, 0 if not
    - bit 2 through 7 (MSD) are reserved for future implementation
* timePlaying (32-bits unsigned integer) : number of seconds spent since the beginning of the sond
* songID (64-bits unsigned integer) : the ID of the song in the database. This allows to use only 8 bytes of data to transmit all the informations about a song (such as the song's name, the artist, the duration, etc.), but it is necessary that the client is aware of the exact database used by the server beforehand (this can be insured by using the database checksum : please see the `request-database-checksum`and `request-database` commands)

#basic commands
Basics commands are the commands that are what you expect a music player to do. They are kind of the default controls and buttons that you find on a standard music player.
##play (#0x01)
###Description
The `play` command orders the music player to play. This command has no effect if the player was already playing, or if the playlist is empty. If the playlist is not empty, and the player is stopped, then the player will start the first song of the playlist (or a random one if the player is in `shuffle` state)
###Parameters
none

##pause (#0x02)
###Description
The `pause` command orders the music player to pause. This command has no effect if the player is already paused or stopped.
###Parameters
none

##toggle-playPause (#0x03)
###Description
The `toggle-playPause`command has the effect of the `play` command or the `pause` command, depending if the player is in paused or play state. This command has no effect if the player is stopped and the playlist is empty.
###Parameters
none

##next (#0x04)
###Description
The `next` command orders the music player to jump to the next track (either the next in the playlist, or a random one if the player is in `shuffle` state). If the currently playing song is the last of the playlist, then the player stops.
###Parameters
none

##previous (#0x05)
###Description
If the music currently playing (or paused) is started since at least 10 seconds, then the `previous` command orders the player to jump to the beginning of the song. Otherwise, this command orders the player to jump to the previously played song. If there is no previously played song, then the player is paused at the beginning of the current song.
###Parameters
none

##toggle-shuffle (#0x06)
###Description
The `toggle-shuffle` command enable or disable the `shuffle` mode. If the `shuffle` mode is enabled, then the music player doesn't take in count the order of the playlist, but will jump to a randomly-selected track at the end of the song.
###Parameters
none

##random-playlist (#0x07)
###Description
The `random-playlist` command orders the player to remove the current playlist (if any), and to create a new playlist composed of the totality of the music library. Then, it the player mode is `shuffle` is enabled.
###Parameters
none

#specific commands
Specific commands are commands that are not usually seen on everyday music players. They are less about the music playing, and more about the server capabilities.
##local-scan (#0x10)
###Description
The `local-scan` command orders the player to perform a search of the music locations to populate the music library. The server should send back to the clients all the modifications done to the database, in order to maintain integrity and coherence between the server-side database and the client-side database.
###Parameters
none

##request-database-checksum (#0x11)
###Description
The `request-database-checksum` command orders the server to calculate a checksum of the database, and to send it back to the client. This allows the client to check if its database is in adequation with the server's database. The server has to respond with a `database-checksum` message.
###Parameters
none

##request-database (#0x12)
###Description
The `request-database` command orders the server to send back the whole database of artists, albums and songs.
###Parameters
none

#command response
Command responses are sent by the server to the clients to give confirmation about the command issued by the client.
##ack (#0x20)
###Description
The `ack` message represents the response to a message.
###Parameters
* command (8-bits unsigned integer) : the command that issued this ACK
* ack (8-bits unsigned integer) : the status of the command result (0 if OK, and an error code otherwise)

##database-checksum (#0x21)
###Description
The `database-checksum` message is sent by the server as a response to `request-database-checksum`. It gives a SHA-512 checksum of the database which can be used to compare the server's database and the client's database, to see if the client need to `request-database`.
###Parameters
* checksum (512-bits unsigned integer) : the checksum of the database calculated by the server.

##database-artist (#0x22)
###Description
The `database-artist` message is sent by the server as a response to `request-database`. It represents a database entry about one artist.
###Parameters
* artistID (64-bits unsigned integer) : the ID of the artist in the database.
* artistNameLength (32-bits unsigned integer) : the length of the artistName array.
* artistName (variable-sized array of 8-bits unsigned integer) : an UTF-8 encoded string containing the name of the artist

##database-album (#0x23)
###Description
The `database-album` message is sent by the server as a response to `request-database`. It represents a database entry about one album.
###Parameters
* albumID (64-bits unsigned integer) : the ID of the album in the database.
* albumNameLength (32-bits unsigned integer) : the length of the albumName array.
* albumName (variable-sized array of 8-bits unsigned integer) : an UTF-8 encoded string containing the name of the album.
* albumCoverLength (32-bits unsigned integer) : the length of the albumCover array. If the album doesn't have an album cover, set this to 0.
* albumCover (variable-sized array of 6-bits unsigned integers) : the base64 representation of the cover picture. Each array element represents one base64 caracter.

##database-song (#0x24)
###Description
The `database-song` message is sent by the server as a response to `request-database`. It represents a database entry about one song.
###Parameters
* songID (64-bits unsigned integer) : the ID of the song in the database.
* albumID (64-bits unsigned integer) : the ID of the song's album.
* artistID (64-bits unsigned integer) : the ID of the song's artist.
* songNameLength (32-bits unsigned integer) : the length of the songName array.
* songName (variable-sized array of 8-bits unsigned integers) : an UTF-8 encoded string containing the song's name.

#information messages
##server-error (#0x30)
###Description
The `server-error` message is sent by the server when an error occured.
###Parameters
* errorCode (16-bits unsigned integer) : the code of the server error. See the server-error enumeration.

##server-informations (#0x31)
###Description
The `server-informations` message is sent by the server to give the client some information about the server.
###Parameters
* protocolVersion (32-bits unsigned integer) : the version of the protocol used by the server.
* numberOfArtists (64-bits unsigned integer) : the number of artists in the database.
* numberOfAlbums (64-bits unsigned integer) : the number of albums in the database.
* numberOfSongs (64-bits unsigned integer) : the number of songs in the database.
* durationOfMusic (256-bits unsigned integer) : the total length of music available in the database.

#security messages
Security messages are messages that are related to the cryptography of the protocol. They are provided to give a simple way to secure the layer of communication between the server and the clients.
##RSA-key (#0x40)
###Description
The `RSA-key` message is used to send the RSA public keys between the server and the client, in order to start an encrypted transmission.
###Parameters
* length (32-bits unsigned integer) : the length of the "Key" array.
* Key (variable-sized array of 8-bits unsigned integers) : an array containing the RSA key.