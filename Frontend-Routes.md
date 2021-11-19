Routes aren't final but they are a concept.

#### Users
- ```/users/:userId``` - Directs to the profile page.

#### Review
- ```/reviews/:reviewId/``` - Gets the review of a product (maybe not necessary).
- ```/reviews/:productId``` - Gets the review of a product.

#### Product
- ```/product/:productId``` - Gets the product show page.
- ```/product/:productId/review``` - Gets the product reviews (maybe not necessary).

#### User + Review
- ```/users/:userId/review``` - Gets the user's reviews.
- ```/users/:userId/review/:reviewId``` - Gets the user's product review.
- ```/users/:userId/review/:reviewIid/new``` - User creates a new review.
- ```/users/:userId/review/:reviewId/edit``` - User may edit a review.
- ```/users/:userId/review/:reviewId/delete``` - User may delete a review.

#### User + Product
- ```/users/:userId/product/:productId``` - Gets a user's "product store".
- ```/users/:userId/product/:productId/new``` - User adds a product a user's store.
- ```/users/:userId/product/:productId/edit``` - User edits a product from their store.
- ```/users/:userId/product/:productId/delete``` - Removes a product from the cart.

#### User + Cart
- ```/users/:userId/cart``` - Gets the user's cart.
- ```/users/:userId/cart/:productId/new``` - Adds a product to the cart (to be modified).
- ```/users/:userId/cart/:productId/edit``` - Edits the cart.
- ```/users/:userId/cart/:productId/delete``` - Removes a product from the cart.

#### User + Order
- ```/users/:userId/order/:orderId``` - Gets the user's order.
- ```/users/:userId/order/:orderId/new``` - Adds a new order.
