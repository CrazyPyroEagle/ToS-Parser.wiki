The S#11 message is sent by the server when the host has successfully attempted to start the game or when the server has automatically decided to start the game (occurs in full lobbies for modes with a fixed role list).

```
// This message contains no parameters.
```

Normally, 10 seconds after receiving this message, if no S#12 (CancelStartCooldown) message is sent, the game will start. However, this behaviour is not mandatory and the server may choose to wait for as long or as little as it wishes.