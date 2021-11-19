### Users
- ```/users/:userId``` - Directs to the profile page.

  **Component Tree:**
    ```jsx
    <UserShow>
        <ReviewsIndex>
             <ReviewsShow> // has delete
             <ReviewsForm> // has edit too
        </ReviewsIndex>
        <UserForm>
    </UserShow>
    ```

### Products
- ```/products``` - Gets the product index page.
- ```/products/:productId``` - Gets the product show page.

  **Component Tree:**
    ```jsx 
    <ProductsIndex>
        <ProductsForm>
    
        <ProductsShow>
            <ReviewList>
                <ReviewForm>
            </ReviewList>
        </ProductsShow>
    </ProductsIndex>
  ```

### Cart
- ```/cart``` - Gets the user's cart.

  **Component Tree:**
    ```jsx 
    <CartIndex>
        <CartIndexItem>
    </CartIndex>
    ```