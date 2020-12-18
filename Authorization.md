# Authorization

Most of the given API`s in this backend are secured with token-authorization.

To get a token, you have to login to an existing User or create a new User.

* **POST: /authenticate**

Request:
```
curl --location --request POST 'http://localhost:8080/authenticate' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username" : "Username",
    "password" : "Password"
}'
```

Return sessiontoken for this User:
```JSON
{
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPbGl2ZXIiLCJleHAiOjE2MDc4Nzc3ODMsImlhdCI6MTYwNzg1OTc4M30.eT2NY_VgOureuXfwzMNgZ9N4FO8mB9zlnx193vm6Qd3ppoFvWjUl-oYTTYDoLnsFzQ54_xZtZTEcHlyg5syuHQ"
}
```

In all following request send this token as a Authorization header leading with "Bearer ".
```
curl --location --request POST 'http://localhost:8080/chatrooms/1' \
--header 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPbGl2ZXIiLCJleHAiOjE2MDc4Nzc3ODMsImlhdCI6MTYwNzg1OTc4M30.eT2NY_VgOureuXfwzMNgZ9N4FO8mB9zlnx193vm6Qd3ppoFvWjUl-oYTTYDoLnsFzQ54_xZtZTEcHlyg5syuHQ' 
```

* **POST: /authenticate**

Request:
```
curl --location --request POST 'http://localhost:8080/register' \
--header 'Content-Type: application/json' \
--data-raw '{   
    "username": "Username",
    "password": "Password"
}'
```
HINT: Username has to be unique!

Return sessiontoken for this User:
```JSON
{
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPbGl2ZXIiLCJleHAiOjE2MDc4Nzc3ODMsImlhdCI6MTYwNzg1OTc4M30.eT2NY_VgOureuXfwzMNgZ9N4FO8mB9zlnx193vm6Qd3ppoFvWjUl-oYTTYDoLnsFzQ54_xZtZTEcHlyg5syuHQ"
}
```

* **POST: /verifyUserNameWithToken**

Request:
```
curl --location --request POST 'http://localhost:8080/verifyUserNameWithToken' \
--header 'Authorization: Bearer serverToken' \
--header 'Content-Type: application/json' \
--data-raw '{
    "userName": "Oliver",
    "jwtToken": "token i want to verify"

}'
```

Return id for this User:

1000
