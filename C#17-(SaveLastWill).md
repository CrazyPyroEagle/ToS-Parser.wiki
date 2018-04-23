The C#17 message is sent by the client whenever the user changes their last will.
The server should ignore this message if it is sent after the client has died.

```
string lastWill;
```

`lastWill` is the user's new last will.