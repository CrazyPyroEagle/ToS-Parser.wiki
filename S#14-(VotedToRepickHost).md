The S#14 message is sent by the server when one of the users in the lobby has voted to repick the host.

```
byte needed;
```

`needed` is the number of additional votes needed for the host to be repicked. The value of `needed` is normally outdated only once the number of users in the lobby changes.