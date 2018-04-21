The S#13 message is sent by the server when a new host for the lobby has been chosen.
The lobby host is normally reselected if the previous host leaves the lobby or if the majority of the lobby has voted to repick the host by sending a C#23 (VoteToRepickHost) message.

```
Player newHost;
```

`newHost` is the identifier of the user who is the lobby's new host.