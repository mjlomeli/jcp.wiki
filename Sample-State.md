
This is still to be corrected. I'm still getting the hang of redux.
```javascript
{
  entities: {
      products: { 
          '1': {
              id: 1, 
              name: "Tabletop fireplace", 
              price: 20.40, 
              description: "Fire pit will burn up to one hour. Flame is safe to cook on."
          },
          '2': {
              id: 2,
              name: "Mama Bear Shirt",
              price: 11.30,
              description: "Womens Tshirt. This super soft premium tee that goes with anything!"
          },
          '3': {
              id: 3,
              name: "Digimon Tag - Removable Crest",
              price: 26.40,
              description: "This is a single Tag and Crest featuring the 8 original DigiDestined from Digimon Adventure."
          }
      },
      users: { 
          '1': { 
              id: 1, 
              email: "user1@domain.com"
          },
          '2': {
              id: 2,
              email: "user2@domain.com"
          },
          '3': {
              id: 3,
              email: "user3@domain.com"
          }
      },
      reviews: { 
          '1': { 
              id: 1, 
              user_id: 3, 
              product_id: 1, 
              rating: 3, 
              comment: "Absolutely love it!"
          },
          '2': {
              id: 2,
              user_id: 2,
              product_id: 2,
              rating: 5,
              comment: "My kids can't agree more! Roar!"
          },
          '3': {
              id: 3,
              user_id: 1,
              product_id: 3,
              rating: 5,
              comment: "Price is too high for the quality but still nice to have."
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
