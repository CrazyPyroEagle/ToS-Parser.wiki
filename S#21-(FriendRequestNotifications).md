The S#21 message may be sent by the server to notify the client of all the authenticated user's pending received friend requests.
It is normally sent after successful client authentication.

```
literal 0x2A Notification[] notifications;
```

`notifications` is the array of all the authenticated user's pending received friend requests.

```
struct Notification {
    string username;
    0x2C;
    literal uint userID;
}
```

`username` is the username of the sender of this friend request.

`userID` is the unique identifier of the sender of this friend request.