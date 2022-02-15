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

- `GET /users/:user_id` : returns the user's account page
- `GET /users/:user_id/orders` : returns a list of a user's orders
- `GET /users/:user_id/shoppingcart` : returns a user's shopping cart

## Products
* `GET /products` : returns all product listings
* `GET /products/:cart_items_id` : returns details about a single product listing

## Shopping Cart
* `POST /shoppingcart` : adds a product to a user's shopping cart
* `PUT /shoppingcart/:cart_items_id` : updates a product in a user's shopping cart
* `DELETE /shoppingcart/:cart_items_id` Removes an item from a user's cart 

