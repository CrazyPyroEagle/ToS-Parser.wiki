The S#2 message is sent by the server when it has entered the client into a lobby.
This is normally a response to a C#30 (Join Lobby) message.

```
bool host;
GameMode mode;
```

If `host` is true, then the client is host, i.e. it will not be ignored if it sends a C#9 (ClickedOnStartButton) message, and, if `mode` has a role catalog, messages C#4 to C#7 will not be ignored too.

`mode` informs the client the game mode for which the lobby is. This information should be used to determine what role list or role catalog to display.