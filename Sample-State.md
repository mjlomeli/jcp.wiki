
This is still to be corrected. I'm still getting the hang of redux.
```javascript
{
  entities: {
      products: { 
          '1': {
              id: 1, 
              name: "Tabletop fireplace", 
              price: 20.40 } 
      },
      users: { 
          '1': { 
              id: 1, 
              email: "user@domain.com"
          }
      },
      reviews: { 
          '1': { 
              id: 1, 
              user_id: 1, 
              product_id: 1, 
              rating: 5, 
              comment: "Absolutely love it!" 
          } 
      }
  },
  ui: {
    loading: true/false,    // Not sure what these are yet
    modal: true/false       // Not sure what these are yet
  },
  errors: {
    login: ["Invalid username or password."],
    review: ["Review rating can not be blank"],
  },
  session: { currentUserId: 1 }
}
```
