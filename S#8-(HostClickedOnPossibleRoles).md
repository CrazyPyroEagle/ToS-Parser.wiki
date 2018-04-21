The S#8 message is sent by the server when the host has selected a role in a catalog.

```
byte selected;
byte scrollPosition;
```

`selected` is the catalog index of the role the host selected.

`scrollPosition` is the position of the host's scroll bar when the selection was made. This parameter should be the same for all game clients.