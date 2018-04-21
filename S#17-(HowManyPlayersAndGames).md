The S#17 message may be sent by the server to inform the client of how many players and games are currently active. Normally, the client displays this information in the chat box.

```
literal uint gameCount;
0x2A;
literal uint playerCount;
```

`gameCount` is the number of games currently active.

`playerCount` is the number of players currently playing.