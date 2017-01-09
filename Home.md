Welcome to the cookie-monsters wiki!


# Sequelize Model Stuff

## Products
### Attributes
*  name
*  description
*  price
*  quantityInStock
*  photo
### Relationships
*  category [hasOneOrMany]

Category
  ID
  name

Users
  username
  firstname
  lastname
  e-mail
  billingAddress
  shippingAddress
  paymentStuff???
  encryptedPassword
  passwordSecret
  isAdmin
  mustResetPWOnNextLogin
  facebookUID
  googleUID
  role (unauth, auth, admin)
  shoppingCart?? session... or does this get persisted to DB?


Order
  OrderID
  TimeStamp
  total
  qualifiesForFreeShipping(nope)
  status: Created -> Processing, Processing -> Cancelled || Completed
  ShippingCarrier (USPS, UPS, FedEx, etc.)
  TrackingNumber
  ---
  Order.hasOne.User (how for unauth users????)
  Order.hasMany.OrderLineItem

OrderLineItem
  quantity
  price
  subtotal
  ---
  OrderLineItem.hasMany.Products


Reviews
  title
  body
  rating
  userSubmittedPhotos(Nope)
  ---
  Review.hasOne.User
  Review.belongsTo.Product

# Roles and Authorization Stuff




