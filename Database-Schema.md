## Schema
### `users`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null, unique |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* `has_many` reservations
* `has_many` favorite_restaurants (through favorites)
* `has_many` owned_restaurants
* `has_many` reviews

### `reservations`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| date | date | not null, indexed, unique |
| time | time | not null, indexed, unique |
| party_size | integer | not null |
| restaurant_id | integer | not null, indexed, foreign key |
| user_id| integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `belongs_to` user
* `belongs_to` restaurant
* index on `date`, unique: true
* index on `time`, unique: true

### `restaurants`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| name | string | not null, indexed, unique |
| cuisine | string | not null |
| description | string | |
| address | string | not null, indexed |
| city | string | not null |
| state | string | not null |
| zipcode | integer | not null |
| phone_number | string | not null, indexed, unique |
| open_time | time | not null |
| close_time | time | not null |
| rating | integer | not null |
| price_range | string | not null |
| owner_id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `belongs_to` owner
* `has_many` favorited (through favorites)
* `has_many` reservations
* `has_many` reviews
* index on `name`, unique: true
* index on `address`, unique: true
* index on `phone_number`, unique: true

### `reviews`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| overall_rating | integer | not null, include: [1, 2, 3, 4, 5] |
| food_rating | integer | not null, include: [1, 2, 3, 4, 5] |
| service_rating | integer | not null, include: [1, 2, 3, 4, 5] |
| ambience_rating | integer | not null, include: [1, 2, 3, 4, 5] |
| value_rating | integer | not null, include: [1, 2, 3, 4, 5] |
| noise_level | integer | not null, include: [1, 2, 3, 4] |
| body | text | |
| author_id |integer | not null, indexed, foreign key |
| restaurant_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `belongs_to` restaurant
* `belongs_to` user
* index on `user_id`, unique: true