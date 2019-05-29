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
* GET `/api/reservations`
* GET `/api/reservations/:id`
* POST `/api/restaurants/:restaurant_id/reservations`
* PATCH `/api/reservations/:id`
* DELETE `/api/reservations/:id`

### `Reviews`
* GET `/api/restaurants/:restaurant_id/reviews`
* GET `/api/restaurants/:restaurant_id/reviews/:id`
* POST `/api/restaurants/:restaurant_id/reviews`
* PATCH `/api/restaurants/:restaurant_id/reviews/:id`
* DELETE `/api/restaurants/:restaurant_id/reviews/:id`

### `Favorites`
* GET `/api/favorites`
* POST `/api/favorites`
* DELETE `/api/favorites` (Custom Route in Favorites Controller)