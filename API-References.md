**Contents**
- [Product](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#product)
- [Address](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#address)
- [Order](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#order)
- [User](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#user)

---

# Product
## Get all products
`GET /products`

## Get by name
`GET /products/name/{name}`

## Get images of product
`GET /products/images/{productId}`

# Address
## Get addresses by user id
`GET /addresses/user/{userId}`

## Create new address
`POST /addresses/user/{userId}`


# Order
## Get order history by user id
`GET /orders/user/{userId}`

## Create order history (Checkout)
`POST /orders/user/{userId}`

# User
## Signin
`POST /users/signin`
`Content-type: application/json`

**Request Body**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`username`|string|yes|username or email.|
|`password`|string|yes|password|

**Example request body**
```json
{
    "username": "flukemdc@gmail.com",
    "password": "1234"
}
```

**Example response**
`200 OK`
```json
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJhdXRoMCIsImlkIjoxLCJleHAiOjE1NDMyNTYyOTcsImVtYWlsIjoiZmx1a2VtZGNAZ21haWwuY29tIiwidXNlcm5hbWUiOiJzYW5kem9uaWdodCJ9.7wb-MWMgx8FsARqpdjJ66Yi4X7lYLACNWO4Vi9lQkiI",
    "userId": 1
}