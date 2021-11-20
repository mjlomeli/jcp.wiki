### Users
- ```/users/:userId``` - Directs to the profile page.

  **Component Tree:**
    ```jsx
    <UserShow>
        <ReviewsIndex>
             <ReviewsIndexItem>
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
            <ReviewIndex>
                <ReviewIndexItem>
            </ReviewIndex>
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