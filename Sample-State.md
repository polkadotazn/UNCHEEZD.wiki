```js
{
    entities: {
     cheeses: {
         1: {
           id: 1,
           name: 'Gorgonzola',
           brand: 'Cheese Co',
           type: 'blue',
           photo_url: 'gorgonzola.jpg'
         },
         2: {
           id: 2,
           name: 'Emmenthal',
           brand: 'Cheese Co2',
           type: 'swiss',
           photo_url: 'emmenth.jpg'
         },
       users: {
         1: {
           id: 1,
           username: 'cheesy_one',
           email_address: 'chz@gmail.com',
           image_url: 'cheeseguy.jpeg'
         }
         2: {
           id: 2,
           username: 'cheeseaddict',
           email_address: 'chzer@gmail.com',
           image_url: 'cheesegirl.jpeg'
         }
       cheeseReviews: {
         1: {
           id: 1,
           cheese_id: 1,
           user_id: 2,
           rating: 3,
           description: 'Not enough flavor'
         }
         2: {
           id: 1,
           cheese_id: 2,
           user_id: 2,
           rating: 4,
           description: 'Great on sandwiches'
         }
    ui: {
      loading(boolean): true/false
    },
    errors: {
      login: ['Invalid login'],
      new cheese: ['Must include name and description'],
    },
    session: {
      currentUser: {
         id: 7,
         username: 'moon_cheese',
      }
   }
}
```