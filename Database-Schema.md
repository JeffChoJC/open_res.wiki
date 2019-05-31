## Schema
### `users`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| fname | string | not null, indexed |
| lname | string | not null, indexed |
| phone_number | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null, unique |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `fname`, `lname`
* index on `email`, unique: true
* index on `phone_number`, unique: true
* index on `session_token`, unique: true
* `has_many` reservations
* `has_many` favorite_restaurants (through favorites)
* `has_many` owned_restaurants
* `has_many` reviews

### `reservations`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| date | date | not null, indexed |
| time | time | not null, indexed |
| party_size | integer | not null |
| restaurant_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `belongs_to` user
* `belongs_to` restaurant
* composite index on [:user_id, :date, :time]

### `restaurants`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| owner_id | integer | not null, indexed, foreign key|
| name | string | not null, indexed, unique |
| cuisine | string | not null, indexed |
| description | string | |
| address | string | not null, indexed |
| city | string | not null, indexed |
| state | string | not null, indexed |
| zipcode | integer | not null, indexed |
| phone_number | string | not null, unique |
| open_time | time | not null |
| close_time | time | not null |
| rating | decimal | not null |
| price_range | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `belongs_to` owner
* `has_many` favorited (through favorites)
* `has_many` reservations
* `has_many` reviews
* index on `name`, unique: true
* index on `address`, unique: true
* index on `phone_number`, unique: true
* index on `cuisine`
* index on `address`
* index on `city`
* index on `state`
* index on 'zipcode

### `reviews`
| **Column Name** | **Data Type** | **Details** |
| - | - | - |
| id | integer | not null, primary key |
| overall_rating | decimal | not null |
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