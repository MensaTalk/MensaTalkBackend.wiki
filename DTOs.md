# ChatMessage

To post a new ChatMessage use the given JSON-Format:

```JSON
{
    "chatRoomId": 1,
    "authorName": "dummyUser",
    "textMessage": "test Message",
    "created_at": "2020-12-13T10:43:13.860+00:00"
}
```

The timestamp ist formatted like `yyyy-mm-ddTHH:mm:ss.SSS+HH:mm`

# ChatRoom

To post a new ChatRoom use the given JSON-Format:

```JSON
{
    "name": "dummyName"
}
```

# UserProfile

To post a new UserProfile use the given JSON-Format:

```JSON
{
    "id": 999,
    "age": 26,
    "interests": "Sasd",
    "status": "Whats up ppl??"
}
```