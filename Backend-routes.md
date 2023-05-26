# Backend Routes

## HTML
+ `GET /` - initial HTML server response 

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns a user's page 
+ `POST /api/users` - creates a new user
+ `PATCH /api/users/:id` - edits a specific user
+ `DELETE /api/users/:id` - delete a user

### `session`
+ `GET /api/session` - restore a previous session
+ `POST /api/session` - log into a new session
+ `DELETE /api/session` - logout of a session

### `listings`
+ `GET /api/listings` - returns all listings
+ `POST /api/listings` - creates a new listing
+ `GET /api/listings/:id` - returns a specific listing
+ `PATCH /api/listings/:id` - edits a specific listing
+ `DELETE /api/listings:id` - deletes a specific listing

### `reservations`
+ `POST /api/reservations` - creates a new reservation
+ `GET /api/reservations/:id` - returns a specific reservation
+ `PATCH /api/reservations/:id` - edits a specific reservation
+ `DELETE /api/reservations/:id` - deletes a specific reservation

### `reviews`
+ `POST /api/reviews` - creates a new review
+ `GET /api/reviews/:id` - returns a specific review
+ `PATCH /api/reviews/:id` - edits a specific review
+ `DELETE /api/reviews:id` - deletes a specific review