# Schema

<img align="top" src="./images/user.svg" alt="user">
<img align="top" src="./images/profile.svg" alt="profile">
<br />
<img align="top" src="./images/orderlist.svg" alt="orderlist">
<img align="top" src="./images/order.svg" alt="order">
<br />
<img align="top" src="./images/review.svg" alt="review">
<img align="top" src="./images/cart.svg" alt="cart">

# Routes
Routes aren't final but they are a concept.
#### Users
 - ```GET /api/users``` - Returns the user information of the User (to be modified).
 - ```POST /api/users``` - Sign up.
#### Session
- ```GET /api/users``` - Login.
- ```POST /api/users``` - Logout.
#### Review
- ```GET /api/users``` - Returns the reviews of a user (to be modified).
- ```POST /api/users/product_id``` - Writes a review of a product.
#### Cart
- ```UPDATE /api/users/id/product/id``` - Adds a product to the cart (to be modified).
- ```DELETE /api/users/id/product/id``` - Removes a product from the cart.
#### Order
- ```GET /api/users/id/order/id``` - Gets an order (to be modified).
- ```POST /api/users/id/order/id``` - Adds an order (to be modified).

# Models
Will be updated in between or toward the end of the project.
# Controllers
Will be updated in between or toward the end of the project.