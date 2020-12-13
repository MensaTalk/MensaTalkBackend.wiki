# Schnittstellen
Alle Schnittstellen sind unter [https://mensatalk.herokuapp.com/](https://mensatalk.herokuapp.com/) erreichbar.

## Chatrooms

* **GET: /chatrooms**

Request: `curl --location --request GET 'http://localhost:8080/chatrooms'`

Return list of all rooms: 
``` JSON
[
    {
        "id": 1,
        "name": "Room 1"
    },
    {
        "id": 2,
        "name": "Room 2"
    },
    {
        "id": 3,
        "name": "Room 3"
    },
    {
        "id": 4,
        "name": "Room 4"
    }
]
```

* **GET: /chatrooms/{id}**

Request: `curl --location --request GET 'http://localhost:8080/chatrooms/1' \
--header 'Authorization: Bearer enterYourAuthTokenHere'`

Return detailed information for one room: 
``` JSON
{
    "id": 1,
    "name": "Room 1"
}
```

## Chatmessages

* **GET: /chatmessages**

Request: `curl --location --request GET 'http://localhost:8080/chatmessages' \
--header 'Authorization: Bearer enterYourAuthTokenHere'`

Return list of all messages: 
``` JSON
[
    {
        "id": 1,
        "chatRoom": {
            "id": 1,
            "name": "Room 1"
        },
        "author": {
            "username": "dummyUser"
        },
        "textMessage": "first message room 1",
        "created_at": "2020-12-13T11:07:53.110+00:00"
    },
    {
        "id": 2,
        "chatRoom": {
            "id": 1,
            "name": "Room 1"
        },
        "author": {
            "username": "dummyUser"
        },
        "textMessage": "second message room 1",
        "created_at": "2020-12-13T11:07:53.122+00:00"
    },
...
]
```

* **GET: /chatmessages/{id}**

Request: `curl --location --request GET 'http://localhost:8080/chatmessages/1' \
--header 'Authorization: Bearer enterYourAuthTokenHere'`

Return detailed information for one message: 
``` JSON
{
    "id": 1,
    "chatRoom": {
        "id": 1,
        "name": "Room 1"
    },
    "author": {
        "username": "dummyUser"
    },
    "textMessage": "first message room 1",
    "created_at": "2020-12-13T11:07:53.110+00:00"
}
```

* **GET: /chatrooms/{id}/chatmessages**

Request: `curl --location --request GET 'http://localhost:8080/chatrooms/1/chatmessages' \
--header 'Authorization: Bearer enterYourAuthTokenHere'`

Return list of all messages in one room: 
``` JSON
[
    {
        "id": 1,
        "chatRoom": {
            "id": 1,
            "name": "Room 1"
        },
        "author": {
            "username": "dummyUser"
        },
        "textMessage": "first message room 1",
        "created_at": "2020-12-13T11:07:53.110+00:00"
    },
    {
        "id": 2,
        "chatRoom": {
            "id": 1,
            "name": "Room 1"
        },
        "author": {
            "username": "dummyUser"
        },
        "textMessage": "second message room 1",
        "created_at": "2020-12-13T11:07:53.122+00:00"
    },
...
]
```

* **POST: /chatmessages**

Request post list of chatmessages: 
```
curl --location --request POST 'http://localhost:8080/chatmessages' \
--header 'Authorization: Bearer enterYourAuthTokenHere' \
--header 'Content-Type: application/json' \
--data-raw '[
    {
        "chatRoomId": 1,
        "authorName": "dummyUser",
        "textMessage": "test Message",
        "created_at": "2020-12-13T10:43:13.860+00:00"
    },
    {
        "chatRoomId": 1,
        "authorName": "dummyUser",
        "textMessage": "test Message 2",
        "created_at": "2020-12-13T10:43:13.860+00:00"
    }
]'
```

Return list of posted messages: 
``` JSON
[
    {
        "id": 6,
        "chatRoom": {
            "id": 1,
            "name": "Room 1"
        },
        "author": {
            "username": "dummyUser"
        },
        "textMessage": "test Message",
        "created_at": "2020-12-13T11:31:53.148+00:00"
    },
    {
        "id": 7,
        "chatRoom": {
            "id": 1,
            "name": "Room 1"
        },
        "author": {
            "username": "dummyUser"
        },
        "textMessage": "test Message 2",
        "created_at": "2020-12-13T11:31:53.148+00:00"
    }
]
```

