# USER
## JOIN
### Join user
```http
POST /accounts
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
POST /accounts/login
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
GET /accounts/verify/{verify_key}
```
* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Reset password
```http
POST /accounts/reset_password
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
POST /accounts/change_password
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
POST /accounts/change_profile_image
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
## Select
### Select favorite menu for initial user
```http
POST /select/favorite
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

# Reviews
## Submit
### Submit a review
```http
POST /foods/{foods_id}/reviews
```
* _Request_

```json
{
"name":"jjeongg94",
"food":"봉골레 파스타",
"score":"4.0",
"message":"It's pretty good"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Update a review
```http
PUT /foods/{foods_id}/reviews/{reviews_id}
```
* _Request_

```json
{
"name":"jjeongg94",
"food":"봉골레 파스타",
"score":"2.0",
"message":"It's not good"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Delete a review
```http
DELETE /foods/{foods_id}/reviews/{reviews_id}
```
* _Request_

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Get a review list
```http
GET /foods/{foods_id}/reviews
```
* _Request_

* _Response_

```json
SUCCESS 
{ 
  "code":"200", 
  "message":"OK" 
  "response":"[ 
    {
      "reviews_id":"1",
      "name":"jjeongg94",
      "date":"2015/2/3",
      "score":"5.0",
      "message":"good!"
    }
  ]"
} 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Get a detail review
```http
GET /foods/{foods_id}/reviews/{reviews_id}
```
* _Request_

* _Response_

```json
SUCCESS 
{ 
  "code":"200", 
  "message":"OK" 
  "response":
    "{
      "reviews_id":"1",
      "name":"jjeongg94",
      "date":"2015/2/3",
      "score":"5.0",
      "message":"good!",
    }"
} 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```