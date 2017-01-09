Welcome to the cookie-monsters wiki!


# Sequelize Model Stuff

## Products
Attributes
*  name
*  description
*  price
*  quantityInStock
*  photo

Relationships
*  category [hasOneOrMany]

## Category
Attributes
*  name

## Users
*  username
*  firstname
*  lastname
*  e-mail
*  billingAddress
*  shippingAddress
*  paymentStuff???
*  encryptedPassword
*  passwordSecret
*  isAdmin
*  mustResetPWOnNextLogin
*  facebookUID
*  googleUID
*  role (unauth, auth, admin)
*  shoppingCart?? session... or does this get persisted to DB?


## Order
Attributes:
* OrderID
* TimeStamp
* total
* qualifiesForFreeShipping(nope)
* status: Created -> Processing, Processing -> Cancelled || Completed
* ShippingCarrier (USPS, UPS, FedEx, etc.)
* TrackingNumber

Relationships
* Order.hasOne.User (how for unauth users????)
* Order.hasMany.OrderLineItem

## OrderLineItem
Attributes
* quantity
* price
* subtotal

Relationships
* OrderLineItem.hasMany.Products

## Reviews
Attributes
* title
* body
* rating
* userSubmittedPhotos(Nope)

Relationships
* Review.hasOne.User
* Review.belongsTo.Product




