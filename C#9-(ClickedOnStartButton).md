The C#9 message is sent by the client when the user attempts to start the game.
The server should ignore the message if the client is not host

```
// This message contains no parameters.
```

The server should respond with a S#11 (HostClickedOnStartButton) message if the game was scheduled to be started, with a S#12 (CancelStartCooldown) message otherwise.
