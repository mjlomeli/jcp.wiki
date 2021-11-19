### `users`
- ```GET /api/users/:user_id``` - Fetches a user's information.
- ```POST /api/users``` - Sign up.
- ```PATCH /api/users/:user_id``` - Updates a user's information.

### `session`
- ```POST /api/session``` - Login.
- ```DELETE /api/session``` - Logout.

### `product`
- ```GET /api/products``` - Fetches the products index.
- ```GET /api/products/:product_id``` - Fetches a product's information.
- ```POST /api/products``` - Creates a new product.
- ```PATCH /api/products/:product_id``` - Updates a product's information.
- ```DELETE /api/products/:product_id``` - Removes a product.

### `review`
- ```GET /api/users/:user_id/reviews``` - Fetches the reviews from a user.
- ```GET /api/products/:product_id/reviews``` - Fetches a product's reviews.
- ```POST /api/products/:product_id/reviews``` - Creates a product review from a user.
- ```PATCH /api/products/:product_id/reviews/:review_id``` - Updates a product's review from a user.
- ```DELETE /api/products/:product_id/reviews/:review_id``` - Deletes a product's review from a user.

### `cart_items`
- ```GET /api/users/:user_id/cart_items``` - Gets the cart items.
- ```POST /api/users/:user_id/cart_items``` - Adds a product to the cart.
- ```DELETE /api/users/:user_id/cart_items/:cart_item_id``` - Removes a product from the cart.
- ```PATCH /api/users/:user_id/cart_items/:cart_item_id``` - Updates a product from the cart (e.g. quantity).
