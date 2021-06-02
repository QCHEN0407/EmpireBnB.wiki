* This app uses the following API routes to dynamically update the page.

### `users`
* POST /api/users - Sign Up

### `session`
* POST /api/session - Log In
* DELETE /api/session - Log Out

### `listing`
* POST /api/search - Show all listings
* DELETE /api/listings/:id - Show a specific listing with details 

### `bookings`
* GET /api/users/:id/bookings - Show a user's booking histories 
* POST /api/bookings - Create a booking for a listing 
* DELETE /api/bookings/:id - Cancel a booking 

### `reviews`
* GET /api/listings/:id/reviews - Show all reviews for a specific listing
* POST /api/reviews - Create a review 
* DELETE /api/reviews/:id - Delete a review


