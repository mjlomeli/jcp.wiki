### Users
- ```/users/:userId``` - Directs to the profile page.

  **Component Tree:**
    ```jsx
    <UserIndex>
  
    <UserShow>
        <UserForm>
    </UserShow>
    ```

### Product
- ```/product``` - Gets the product index page.
- ```/product/:productId``` - Gets the product show page.

  **Component Tree:**
    ```jsx 
    <ProductIndex>
    <ProductForm>
    
    <ProductShow>
        <ReviewList>
            <ReviewForm>
        </ReviewList>
    </ProductShow>
  ```

### Cart
- ```/cart``` - Gets the user's cart.

  **Component Tree:**
    ```jsx 
    <CartIndex>
        <CartIndexItem>
    </CartIndex>
    ```