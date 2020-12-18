All API`s are available on [https://mensatalk.herokuapp.com/](https://mensatalk.herokuapp.com/).

## Users

* **GET: /users**

Request: `curl --location --request GET 'http://localhost:8080/users' \
--header 'Authorization: Bearer myToken'`

Return list of all users: 
``` JSON
[
    {
        "id": 1,
        "username": "dummyUser",
        "age": 26,
        "interests": "Sports, Coding, Food",
        "status": "Whats up ppl??"
    },
    {
        "id": 999,
        "username": "abteilung6",
        "age": 26,
        "interests": "Sports, Coding, Food",
        "status": "Whats up ppl??"
    },
    {
        "id": 1000,
        "username": "Oliver",
        "age": 0,
        "interests": null,
        "status": null
    }
]
```

* **GET: /users/{id}**

Request: `curl --location --request GET 'http://localhost:8080/users/999' \
--header 'Authorization: Bearer myToken'`

Return detailed information for one user: 
``` JSON
{
    "id": 999,
    "username": "abteilung6",
    "age": 26,
    "interests": "Sports, Coding, Food",
    "status": "Whats up ppl??"
}
```

* **PUT: /users**

Request post list of chatmessages: 
```
curl --location --request PUT 'http://localhost:8080/users' \
--header 'Authorization: Bearer myToken' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id": 999,
    "username": "abteilung6",
    "age": 26,
    "interests": "Sasd",
    "status": "Whats up ppl??"
}'
```

Return updated user: 
``` JSON
{
    "id": 999,
    "username": "abteilung6",
    "age": 26,
    "interests": "Sasd",
    "status": "Whats up ppl??"
}
```

