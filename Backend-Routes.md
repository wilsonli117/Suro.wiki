# Backend Routes

## HTML

* `GET / StaticPagesController#root`

## API Endpoints 

### users

* `GET /api/users/:id` - returns user information for host information and user profiles (user profiles are globally available)
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user
* `DELETE /api/users/:id` - delete user

### session 

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### cars

* `GET /api/cars` - returns cars, filtered by user inputted search params (location, availability, features)
* `GET /api/cars/:id` - returns a car, with all information needed for its listing page
* `POST /api/cars` - create a new car listing
* `PATCH /api/cars/:id`- edit a car listing
* `DELETE /api/cars/:id` - remove a car listing

### features

* GET `/api/features/` - returns all features
* POST `/api/features` - create a feature
* UPDATE `/api/features/:id`- update a feature, can not update 'core' features
* DELETE `/api/features/:id` - remove a feature, can not remove 'core' features

### bookings

* `POST /api/bookings` - create a booking
* `PATCH /api/bookings/:id` - edit a booking (only dates)
* `DELETE /api/bookings/:id` - cancel a booking

### reviews

* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

