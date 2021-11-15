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
