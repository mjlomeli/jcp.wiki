Routes aren't final but they are a concept.

#### Users
- ```/users/:user_id``` - Directs to the profile page.

#### Review
- ```/reviews/:review_id/``` - Gets the review of a product (maybe not necessary).
- ```/reviews/:product_id``` - Gets the review of a product.

#### Product
- ```/product/:product_id``` - Gets the product show page.
- ```/product/:product_id/review``` - Gets the product reviews (maybe not necessary).

#### User + Review
- ```/users/:user_id/review``` - Gets the user's reviews.
- ```/users/:user_id/review/:review_id``` - Gets the user's product review.
- ```/users/:user_id/review/:review_id/new``` - User creates a new review.
- ```/users/:user_id/review/:review_id/edit``` - User may edit a review.
- ```/users/:user_id/review/:review_id/delete``` - User may delete a review.

#### User + Product
- ```/users/:user_id/product/:product_id``` - Gets a user's "product store".
- ```/users/:user_id/product/:product_id/new``` - User adds a product a user's store.
- ```/users/:user_id/product/:product_id/edit``` - User edits a product from their store.
- ```/users/:user_id/product/:product_id/delete``` - Removes a product from the cart.

#### User + Cart
- ```/users/:user_id/cart``` - Gets the user's cart.
- ```/users/:user_id/cart/:product_id/new``` - Adds a product to the cart (to be modified).
- ```/users/:user_id/cart/:product_id/edit``` - Edits the cart.
- ```/users/:user_id/cart/:product_id/delete``` - Removes a product from the cart.

#### User + Order
- ```/users/:user_id/order/:order_id``` - Gets the user's order.
- ```/users/:user_id/order/:order_id/new``` - Adds a new order.
