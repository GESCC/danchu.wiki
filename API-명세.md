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
SUCCESS { "code":"900", "message":"success login" } 
```
```json
FAIL { "code":"901", "message":"Not exist email"}
FAIL { "code":"902", "message":"Not correct password"}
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

# Food
## Menu
### Register menu
```http
POST /foods
```
* _Request_

```json
{
"name":"봉골레 파스타",
"price":"8000",
"category":"파스타",
"avg_score":"0.0",
"image_main":"pasta.jpg",
"image_extra":"pasta_thumbnail.jpg",
"restaurant_seq":"1"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" }
```
```json
FAIL { "code":"500", "message":"Duplicated name"}
```

### Select menu
```http
GET /foods?page={page}
```
* _Response_

```json
SUCCESS { "code":"200", "message":"OK", "data": 
[ {
"seq":"1",
"name":"봉골레 파스타",
"price":"8000",
"category":"파스타",
"avg_score":"2.0",
"image_main":"pasta.jpg",
"image_extra":"pasta_thumbnail.jpg",
"created":"2017-03-13 17:51:51",
"restaurant_seq":"1"
},
{
"seq":"2",
"name":"고르곤졸라",
"price":"8000",
"category":"pizza",
"avg_score":"2.0",
"image_main":"pizza.jpg",
"image_extra":"pizza_thumbnail.jpg",
"created":"2017-03-13 17:51:51",
"restaurant_seq":"1"
} ]
} 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Select menu by category
```http
GET /foods?page={page}&category={category}
```
* _Response_

```json
SUCCESS { "code":"200", "message":"OK", "data": 
{
"seq":"1",
"name":"봉골레 파스타",
"price":"8000",
"category":"파스타",
"avg_score":"2.0",
"image_main":"pasta.jpg",
"image_extra":"pasta_thumbnail.jpg",
"created":"2017-03-13 17:51:51",
"restaurant_seq":"1"
}
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Update menu
```http
PUT /foods/{food_id}
```
* _Request_

```json
{
"name":"봉골레 파스타",
"price":"8000",
"avg_score":"2.0",
"image_main":"pasta.jpg",
"image_extra":"pasta_thumbnail.jpg",
"created":"2017-03-13 17:51:51",
"restaurant_seq":"1"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Delete menu
```http
DELETE /foods?name={name}&restaurantseq={restaurant_seq}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

# Restaurant
## Register
### Register restaurant
```http
POST /restaurants
```
* _Request_

```json
{
"name":"리틀 파스타",
"avg_score":0,
"location_coord":"0,0",
"location_text":"서울시 노원구 공릉동",
"phone_number":"02-1234-5678",
"image_main":"main.jpg",
"image_extra":"extra.jpg"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Duplicated name"}
```

### Select restaurant
```http
GET /restaurants/{restaurant_id}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK", "data": 
{
"seq":"1",
"name":"리틀 파스타",
"avg_score":0,
"location_coord":"0,0",
"location_text":"서울시 노원구 공릉동",
"phone_number":"02-1234-5678",
"image_main":"main.jpg",
"image_extra":"extra.jpg",
"food":
[ {
"seq":"2",
"name":"고르곤졸라",
"price":"8000",
"category":"pizza",
"avg_score":"2.0",
"restaurant":"리틀 파스타",
"image_main":"pizza.jpg",
"image_extra":"pizza_thumbnail.jpg",
"created":"2017-03-13 17:51:51",
"restaurant_seq":"1"
},
{
"seq":"1",
"name":"봉골레 파스타",
"price":"8000",
"category":"파스타",
"avg_score":"2.0",
"restaurant":"리틀 파스타",
"image_main":"pasta.jpg",
"image_extra":"pasta_thumbnail.jpg",
"created":"2017-03-13 17:51:51",
"restaurant_seq":"1"
} ]
} } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Update restaurant
```http
PUT /restaurants/{restaurant_id}
```
* _Request_

```json
{
"name":"리틀 파스타",
"avg_score":3.0,
"location_coord":"0,0",
"location_text":"서울시 노원구 공릉동",
"phone_number":"02-1234-5678",
"image_main":"main.jpg",
"image_extra":"extra.jpg"
}
```

* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Delete restaurant
```http
DELETE /restaurants/{restaurnat_name}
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
* _Response_

```json
SUCCESS { "code":"200", "message":"OK" } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Get a review list
```http
GET /foods/{foods_id}/reviews&offset=30&limit=10
```
* _Response_

```json
SUCCESS { "code":"200", "message":"OK", "result":
[ { 
"seq":"1",
"score":"2.0", 
"message":"It's not good",
"created":"2017-03-13 17:51:51",
"user_seq":"1", 
"food_seq":"1", 
"restaurant_seq":"1"
},
{ 
"seq":"1",
"score":"2.0", 
"message":"It's not good",
"created":"2017-03-13 17:51:51",
"user_seq":"1", 
"food_seq":"1", 
"restaurant_seq":"1"
}
] } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```

### Get a detail review
```http
GET /foods/{foods_id}/reviews/{reviews_id}
```
* _Response_

```json
SUCCESS { "code":"200", "message":"OK", "result" : { "seq":"1", "score":"2.0", "message":"It's not good", "created":"2017-03-13 17:51:51", "user_seq":"1", "food_seq":"1", "restaurant_seq":"1" } } 
```
```json
FAIL { "code":"500", "message":"Server Internal Error"}
```