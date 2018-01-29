# Frontend Routes
* /login
* /signup
* /cheeseboard - cheese feed, homepage
* /users/:userId - user profile
* /cheese/new - create a cheese
* /cheese/:cheeseId - cheese's show page
* /cheese/:cheeseId/reviews - reviews of a specific cheese
* /cheese/:cheeseId/reviews/new - new review of a specific cheese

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

### Cheese Reviews
* GET /api/cheeses/:id/reviews - return reviews of a cheese
* POST /api/cheeses/:id/reviews - create a cheese reviews
* PATCH /api/cheese/:id/reviews/:id - edit a cheese review

### Cheese Flavor Profiles
* GET /api/cheeses/:id/flavors - return the flavor profile of a cheese
* POST /api/cheeses/:id/flavors - vote on a cheese flavor profile
* DELETE /api/cheese/:id/flavors/:id - delete a cheese flavor profile vote