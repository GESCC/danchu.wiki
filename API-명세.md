# USER
## JOIN
### Join user
```http
POST /account
```
* _Request_

```json
{
"email":"yjs930915@gmail.com",
"password":"halim1209",
"name":"genie",
"account_type":"1",
"profile_image":"test.jpg"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Login
```http
POST /account/login
```
* _Request_

```json
{
"email":"yjs930915@gmail.com",
"password":"halim1209",
"name":"genie"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Verify
```http
GET /account/verify/{verify_key}
```
* _Request_
{
"email":"yjs930915@gmail.com"
}

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Reset password
```http
POST /account/reset_password
```
* _Request_

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Change password
```http
POST /account/change_password
```
* _Request_

```json
{
"password":"halim1209"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Change profile_image
```http
POST /account/change_profile_image
```
* _Request_

```json
{
"profile_image":"test.jpg"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

# Listing
## Join
### Select favorite menu for initial user
```http
POST /recommend/favorite
```
* _Request_

```json
[
{
"name":"봉골레 파스타",
"category":"파스타"
},
{
"name":"돌솥비빔밥",
"category":"비빔밥"
}
]
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

## Recommend
### Recommend menu
```http
POST /recommend
```
* _Request_

```json
{
"name":"genie"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```