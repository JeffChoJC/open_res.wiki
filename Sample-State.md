```js
{
  entities: {
    users: {
      13: {
        id: 13,
        email: 'john_doe@gmail.com',
        fname: 'John',
        lname: 'Doe',
        phone_number: '(123)456-7890',
        listed_restaurant_ids: [2, 10],
        reservation_ids: [11, 9],
        favorite_ids: [1, 2, 3],
        review_ids: [2,5]
      }
    }
    restaurants: {
      1: {
        id: 1,
        ownerId: 13,
        name: 'Fig & Olive',
        address: '10 E 52nd Street',
        stars: 4.3,
        price_range: '$31 - $50',
        city: 'New York',
        state: 'NY',
        zipcode: '10021',
        phone_number: '(212)319-2002',
        open_time: '11:00:00',
        close_time: '22:00:00',
        cuisine: 'Mediterranean',
        photo_urls: [1, 2, 3],
        reservation_ids: [1, 9, 21, 32],
        review_ids: [11, 20, 27],
        favorited_ids: [2, 9, 11]
      }
      // ...more restaurants
    }
    reservations: {
      9: {
        id: 9,
        user_id: 11,
        restaurant_id: 1,
        time: '19:30:00',
        date: '06/07/2019'
        seats: 2,
      }
      // ...more reservations
    }
    favorites: {
      11: {
        id: 11,
        user_id: 1,
        restaurant_id: 1,
      }
      // ...more favorites
    }
    reviews: {
      18: {
        id: 18,
        author_id: 4,
        restaurant_id: 1,
        overall_rating: 4.3,
        food_rating: 4,
        service_rating: 5,
        ambience_rating: 4,
        value_rating: 4,
        noise_level: 2,
        body: 'Lick-my-spoon good.'
      }
      // ...more reviews
    }
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username/password."] 
    reservations_form: ["Reservation requested is unavailable."],
  },
  
  session: {
    current_user_id: 1 
}
```