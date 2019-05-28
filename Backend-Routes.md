## `HTML`
* GET `/` StaticPagesController#root

## `API ENDPOINTS`
### `Users`
* GET `/api/users/:id`
* POST `/api/users`

### `Session`
* POST `/api/session`
* DELETE `/api/session`

### `Restaurants`
* GET `/api/restaurants`
* GET `/api/restaurants/:id`
* POST `/api/restaurants/`
* PATCH `/api/restaurants/:id`

### `Reservations`
* GET `/api/users/:id/reservations`
* GET `/api/users/:id/reservations/reservationId`
* GET `/api/reservations/:id`
* POST `/api/restaurants/:id/reservations`
* PATCH `/api/reservations/:id`
* DELETE `/api/reservations/:id`

### `Reviews`
* GET `/api/restaurants/:id/reviews`
* GET `/api/reviews/:id`
* POST `/api/restaurants/:id/reviews`
* PATCH `/api/reviews/:id`
* DELETE `/api/reviews/:id`

### `Favorites`
* GET `/api/users/:id/favorites`
* POST `/api/favorites`
* DELETE `/api/favorites/:id`