### Users
- ```/users/:userId``` - Directs to the profile page.

  **Components:**
    ```jsx
    <UserIndex />
    <UserShow>
        <UserForm />
    </ UserShow>
    ```

### Product
- ```/product``` - Gets the product index page.
- ```/product/:productId``` - Gets the product show page.

  **Components:**
    ```jsx 
    <ProductIndex />
    <ProductForm />
    
    <ProductShow>
        <ReviewList>
            <ReviewForm />
        </ReviewList>
    </ ProductShow>
  ```

### Cart
- ```/cart``` - Gets the user's cart.

  **Components:**
    ```jsx 
    <CartIndex>
        <CartIndexItem />
    </ CartIndex>
    ```