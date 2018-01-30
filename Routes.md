# Frontend Routes
* /login
* /signup
* /home - global review feed, homepage
* /cheeseboard - cheese list
* /users/:userId - user profile
* /cheese/new - create a cheese
* /cheese/:cheeseId - cheese's show page
* /cheese/:cheeseId/edit - edit a cheese

# API Endpoints
### Users
* GET /api/users/:id - user profile page
* POST /api/users - create a new user

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Cheeses
* GET /api/cheeses - returns relevant cheese list (filtered by data/params)
* GET /api/cheeses/:id - returns specific cheese
* POST /api/cheeses/ - create a new cheese
* PATCH /api/cheeses/:id - edit a cheese

### Cheese Reviews
* GET /api/cheeses/:id/reviews - return reviews of a cheese
* POST /api/cheeses/:id/reviews - create a cheese reviews
* PATCH /api/cheese/:id/reviews/:review_id - edit a cheese review

### Cheese Flavor Profiles
* GET /api/cheeses/:id/flavors - return the flavor profile of a cheese
* POST /api/cheeses/:id/flavors - vote on a cheese flavor profile
* DELETE /api/cheese/:id/flavors/:flavor_id - delete a cheese flavor profile vote