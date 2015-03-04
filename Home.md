# Resources
## POST /api/login
##### Description
* Performs user authentication with username (`uid`) and password
* returns access token that can be used for subsequent authenticated requests
    - token must be delivered in `X-Access-Token` header in future requests

##### Request Body
```
{
    "uid": "myuser",
    "password": "mypass"
}
```

##### Response
```
{
    "token": "hgZtdrfTdsjhUfZh8gt6Drse",
    "expires": 123456789123,
    "uid": "myuser"
}
```