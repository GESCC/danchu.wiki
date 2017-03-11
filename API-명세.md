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
