The S#6 message is sent by the server when a chat box message visible in the client's current game state has been sent when the client is in a lobby or a game.

```
switch (IN_LOBBY) {
    case true:
        0xFF;
        break;
}
Player sender;
string message;
```

`sender` is the identifier of the user or player who sent the message.

`message` is the chat box message sent by the user or player.