The C#5 message is sent by the client when the user has added a role to the role list.
The server should ignore the message if the client is not host or if the user may not add the role to the role list.

```
Role added;
```

`added` is the role the user added to the role list. This may be any role available to the brand of the lobby's game mode.