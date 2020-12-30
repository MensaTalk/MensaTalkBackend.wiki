All API`s are available on [https://mensatalk.herokuapp.com/](https://mensatalk.herokuapp.com/).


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

* **POST: /chatrooms**

curl --location --request POST 'http://localhost:8080/chatrooms' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "New Table Name!"
}'

Return detailed information for new room:
``` JSON
{
    "id": x,
    "name": "New Table Name!"
}
```