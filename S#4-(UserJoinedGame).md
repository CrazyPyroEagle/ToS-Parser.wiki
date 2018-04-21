The S#4 message is sent by the server when a user has joined the client's active lobby.
This message is also used to inform the client of who was already in the lobby after S#2 (CreateLobby).

```
bool host;
bool display;
string username;
0x2A;
Player id;
LobbyIcon icon;
```

If `host` is true, then the user is the host of the lobby.

If `display` is true, then the client should notify the player in some way of the user joining. This is normally done with a "[username] joined the game." message.

`username` is the username of the user who joined the lobby.

`id` is the user's position in the lobby user list.

`icon` is the user's selected lobby icon. The client should attempt to display the corresponding lobby icon.