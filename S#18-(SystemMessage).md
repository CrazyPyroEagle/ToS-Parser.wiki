The S#18 message may be sent by the server to inform the client of a system message, which are normally restart announcements or messages from an authorized client sending a C#24 (SendSystemMessage) message with the appropriate parameters.

```
string message;
```

`message` is the system message that the client should display to the player.