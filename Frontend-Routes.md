### Users
- ```/users/:userId``` - Directs to the profile page.

  **Component Hierarchy:**
    ```jsx
    <UserIndex>
  
    <UserShow>
        <UserForm>
    </UserShow>
    ```

### Product
- ```/product``` - Gets the product index page.
- ```/product/:productId``` - Gets the product show page.

  **Component Hierarchy:**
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

  **Component Hierarchy:**
    ```jsx 
    <CartIndex>
        <CartIndexItem>
    </CartIndex>
    ```