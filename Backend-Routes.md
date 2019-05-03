# Backend Routes

## HTML

* GET StaticPagesController#root

## API EndPoints
### users

* GET /api/users - returns user information
* POST /api/users - Signup

### session

* POST /api/session - login
* DELETE /api/session - logout

### products

* GET /api/products - returns all products
* GET /api/products/:id - returns product
* POST /api/products - creates a product
* PATCH /api/products/:id - edits a product
* DELETE /api/products/:id - removes a product

### reviews

* POST /api/reviews - creates a review for product
* PATCH /api/reviews/:id/edit - updates review
* DELETE /api/reviews/:id - deletes review

### cart_items

* POST /api/cart_items - creates cart_item for cart with product_id and cart_id
* PATCH /api/cart_items/:id - updates cart items in cart
* DELETE /api/cart_items/:id - removes an item from the cart