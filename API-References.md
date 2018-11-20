
**Contents**
- [Product](#product)
- [Address](#address)
- [Order](#order)
- [User](#user)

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

**Request Params**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`userId`|string|yes|Id of user|

**Example request body**
```json
[
    {
        "id": 47,
        "name": "พชรพล อภิธนพัฒน์",
        "address": "56",
        "district": "bangbon",
        "state": "bangkok",
        "province": "bangkok",
        "postcode": "10150"
    },
    {
        "id": 48,
        "name": "พชรพล อภิธนพัฒน์",
        "address": "56",
        "district": "bangbon",
        "state": "bangkok",
        "province": "bangkok",
        "postcode": "10150"
    },
    {
        "id": 49,
        "name": "พชรพล อภิธนพัฒน์",
        "address": "56",
        "district": "bangbon",
        "state": "bangkok",
        "province": "bangkok",
        "postcode": "10150"
    }
]
```

## Create new address
`POST /addresses/user/{userId}`
`Content-type: application/json`

**Request Params**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`userId`|string|yes|Id of user|

**Request Body**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`name`|string|yes|ชื่อผู้รับ|
|`address`|string|yes|ที่อยู่ ex. 'KMUTT 114 Prachautid Rd.' |
|`district`|string|yes|แขวง|
|`state`|string|yes|เขต|
|`province`|string|yes|จังหวัด|
|`postcode`|string|yes|รหัสไปรษณีย์|

**Example request body**
```json
{
	"name": "พชรพล อภิธนพัฒน์",
	"address": "56",
	"state": "bangkok",
	"province": "bangkok",
	"postcode": "10150",
	"district": "bangbon"
}
```

**Example response**
`200 OK`
```json
{
    "id": 40,
    "name": "พชรพล อภิธนพัฒน์",
    "address": "56",
    "district": "bangbon",
    "state": "bangkok",
    "province": "bangkok",
    "postcode": "10150"
}
```

# Order
## Get order history by user id
`GET /orders/user/{userId}`

## Create order history (Checkout)
`POST /orders/user/{userId}`
`Content-type: application/json`

**Request Params**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`userId`|string|yes|Id of user|

**Request Body**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`buyerId`|string|yes|ไอดีของ user.|
|`orderDetails`|array|yes|รายการ OrderDetail|
|`paymentId`|string|no|ไอดีของ PaymentMethod.|
|`shipmentMethodId`|string|yes|ไอดีของ ShipmentMethod.|
|`shipmentAddress`|ShipmentAddress|yes|ข้อมูลที่อยู่จัดส่ง|


**Example request body**
```json
{
	"buyerId": 1,
	"orderDetails": [],
	"paymentId": null,
	"shipmentMethodId": 1,
	"shipmentAddress": {
		"name": "My Addresss .inc",
		"address": "ssss",
		"district": "Bangbon",
		"state": "Bangbon",
		"province": "Nontaburi",
		"postcode": "10111"
	}
}
```

**Example response**
`200 OK`
```json
{
    "id": 8,
    "orderDetails": [],
    "payment": null,
    "shipment": {
        "id": 18,
        "price": 0,
        "trackingNumber": null,
        "shipmentAddress": {
            "id": 57,
            "name": "My Addresss .inc",
            "address": "ssss",
            "district": "Bangbon",
            "state": "Bangbon",
            "province": "Nontaburi",
            "postcode": "10111"
        }
    },
    "status": "pending"
}
```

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