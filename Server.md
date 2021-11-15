# Schema

#### ```Users```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```id```              | int      | not null, primary key     |
| ```email```           | String   | not null, indexed, unique |
| ```password_digest``` | String   | not null, indexed, unique |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |
- indexed on email ```email, unique: true```
- indexed on password_digest ```password_digest, unique: true```
- indexed on email ```email, unique: true```

#### ```Profile```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```user_id```              | int      | not null, primary key     |
| ```name```           | String   |          |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |


#### ```Review```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```user_id```              | int      | not null, primary key     |
| ```product_id```           | int   | not null, primary key         |
| ```rating``` | int   | not null |
| ```comment``` | String   |  |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |


#### ```Product```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```id```              | int      | not null, primary key     |
| ```name```           | String   | not null         |
| ```price``` | float   | not null |
| ```description```           | String   | not null      |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |



### ```Cart```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```user_id```              | int      | not null, primary key     |
| ```product_id```           | int   | not null         |
| ```quantity``` | int   | not null |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |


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