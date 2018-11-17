**Contents**
- [Product](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#product)
- [Address](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#address)
- [Order](https://github.com/pasutnon/Software-Process/wiki/API-References/_edit#order)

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

