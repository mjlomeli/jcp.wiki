Routes aren't final but they are a concept.

#### Users
- ```GET /users/:id``` - Directs to the profile page.
- ```GET /users/:user_id/review/:review_id``` - Gets the user's product review
- ```GET /users/:user_id/review/:review_id/edit``` - User may edit a review
- ```GET /users/:user_id/review/:review_id/delete``` - User may delete a review
- ```GET /users/:user_id/review/:review_id/new``` - User creates a new review
#### Review
- ```GET /review/:review_id/``` - Gets the user's review of a product.
- ```GET /review/product_id``` - 
#### Cart
- ```UPDATE /api/users/id/product/id``` - Adds a product to the cart (to be modified).
- ```DELETE /api/users/id/product/id``` - Removes a product from the cart.
#### Order
- ```GET /api/users/id/order/id``` - Gets an order (to be modified).
- ```POST /api/users/id/order/id``` - Adds an order (to be modified).

<h2>Models</h2>
Will be updated in between or toward the end of the project.
<h2>Controllers</h2>
Will be updated in between or toward the end of the project.