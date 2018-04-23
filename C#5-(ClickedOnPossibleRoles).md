The C#5 message is sent by the client whenever the user selects a role in the active catalog.
The server should ignore the message if the client is not host.

```
byte selected;
byte scrollPosition;
```

`selected` is the catalog index of the role the user selected.
`scrollPosition` is the position of the user's scroll bar when the selection was made. This parameter should be the same for all game clients.