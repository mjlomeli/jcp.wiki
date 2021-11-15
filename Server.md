# Schema


## ```Users```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```id```              | int      | not null, primary key     |
| ```email```           | String   | not null, indexed, unique |
| ```password_digest``` | String   | not null, indexed, unique |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |
- indexed on email ```email, unique: true```
- indexed on password_digest ```password_digest, unique: true```

<br />

## ```Profiles```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```user_id```              | int      | not null, primary key, foreign key     |
| ```name```           | String   |          |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |
- ```user_id``` references ```users```

<br />

## ```Products```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```id```              | int      | not null, primary key     |
| ```name```           | String   | not null         |
| ```price``` | float   | not null |
| ```description```           | String   | not null      |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |

<br />

## ```Reviews```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```user_id```              | int      | not null, primary key     |
| ```product_id```           | int   | not null, primary key         |
| ```rating``` | int   | not null |
| ```comment``` | String   |  |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |
- indexed on ```[:user_id, :product_id], unique true```
- ```user_id``` references ```users```
- ```product_id``` references ```products```

<br />


## ```Carts```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```user_id```              | int      | not null, primary key     |
| ```product_id```           | int   | not null, primary key         |
| ```quantity``` | int   | not null |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |
- indexed on ```[:user_id, :product_id], unique true```
- ```user_id``` references ```users```
- ```product_id``` references ```products```

<br />

## ```Orders```
|        **name**       |    **id**   | **details**   |
|:---------------:|:--------:|---------------------------|
| ```id```              | int      | not null, primary key     |
| ```user_id```              | int      | not null, primary key     |
| ```product_id```           | int   | not null, primary key         |
| ```quantity``` | int   | not null |
| ```created_at```      | Datetime | not null                  |
| ```updated_at```      | Datetime | not null                  |
- indexed on ```[:id, :user_id, :product_id], unique true```
- ```user_id``` references ```users```
- ```product_id``` references ```products```

#### Reason for 3 way primary key
Users can purchase the same product as other users and this can be satisfied with a 2-way primary key
```[:user_id, :product_id]```, but a 3 way primary key satisfies a user making multiple orders of the 
same product ```[:id, :user_id, :product_id]```.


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