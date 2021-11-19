##### Users
- ```GET /api/users/:user_id``` - Fetches a user's information.
- ```POST /api/users``` - Sign up.
- ```PATCH /api/users/:user_id``` - Updates a user's information.
##### Session
- ```POST /api/session``` - Login.
- ```DELETE /api/session``` - Logout.
#### Product
- ```GET /api/products``` - Fetches the products index.
- ```GET /api/products/:product_id``` - Fetches a product's information.
- ```POST /api/products``` - Creates a new product.
- ```PATCH /api/products/:product_id``` - Updates a product's information.
- ```DELETE /api/products/:product_id``` - Removes a product.
##### Review
- ```GET /api/users/:user_id/reviews``` - Fetches the reviews from a user.
- ```PATCH /api/users/:user_id/products/:product_id/reviews``` - Updates a product's review from a user.
- ```POST /api/products/:product_id/reviews``` - Fetches a product's reviews.
##### Cart
- ```GET /api/users/:user_id/carts``` - Gets the cart items.
- ```POST /api/users/:user_id/carts/:cart_item_id``` - Adds a product to the cart.
- ```DELETE /api/users/:user_id/carts/:cart_id``` - Removes a product from the cart.
##### Order
- ```GET /api/users/:user_id/order/:order_id``` - Gets an order.
- ```POST /api/users/:user_id/order``` - Adds an order.

<h2>Models</h2>
Will be updated in between or toward the end of the project.
<h2>Controllers</h2>
Will be updated in between or toward the end of the project.