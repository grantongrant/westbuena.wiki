## Splash

This route renders the landing page of the site. Users, regardless of account status, will be able to browse products from this page. Users will be able to log in, create an account, or enter the site as a demo user.

- `GET /`

## Authentication
Users can create an account, log in, or log in as demo user.

- `GET /signup`
- `POST /signup`
- `GET /login`
- `POST /login`

## Users

- `GET /users/:user_id`: returns the user's account page
- `GET /users/:user_id/orders`: returns a list of a user's orders
- `GET /users/:user_id/shoppingcart`: returns a user's shopping car

## Products
* `GET /products` : returns all product listings
* `GET /products/:product_id` : returns details about a single product listing

## Shopping Cart
* `POST /shoppingcart`: Adds an item to a user's cart
* `PUT /cart_items/:item_id` Updates an item in a user's cart
* `DELETE /cart_items/:item_id` Removes an item from a user's cart 

