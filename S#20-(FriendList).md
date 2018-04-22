The S#20 message may be sent by the server to inform the client of all the user's friends, their online status, and whether they have Coven or not.
It is normally sent after successful client authentication.

```
literal 0x2A Friend[] friends;
```

`friends` is the array of all the authenticated user's friends.

```
struct Friend {
    string username;
    0x2C;
    literal uint friendID;
    0x2C;
    OnlineStatus status;
    0x2C;
    literal bool coven;
}
```

`username` is the username of this friend.

`friendID` is the unique identifier of this friend.

`status` is the online status of this friend.

If `coven` is true, then this friend owns Coven.