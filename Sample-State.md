```js
{
  entities: {
    users: {
      13: {
        id: 13,
        email: 'john_doe@gmail.com',
        firstName: 'John',
        lastName: 'Doe',
        phoneNumber: '(123)456-7890',
        listedRestaurantIds: [2, 10],
        reservationIds: [11, 9],
        favoriteIds: [1, 2, 3],
        reviewIds: [2,5]
      }
    }
    restaurants: {
      1: {
        id: 1,
        ownerId: 13,
        name: 'Fig & Olive',
        address: '10 E 52nd Street',
        stars: 4.3,
        priceRange: '$31 - $50',
        city: 'New York',
        state: 'NY',
        zipcode: '10021',
        phone_number: '(212)319-2002',
        openTime: '11:00:00',
        closeTime: '22:00:00',
        cuisine: 'Mediterranean',
        photoUrls: [1, 2, 3],
        reservationIds: [1, 9, 21, 32],
        reviewIds: [11, 20, 27],
        favoritedIds: [2, 9, 11]
      }
      // ...more restaurants
    }
    reservations: {
      9: {
        id: 9,
        userId: 11,
        restaurantId: 1,
        time: '19:30:00',
        date: '06/07/2019'
        seats: 2,
      }
      // ...more reservations
    }
    favorites: {
      11: {
        id: 11,
        userId: 1,
        restaurantId: 1,
      }
      // ...more favorites
    }
    reviews: {
      18: {
        id: 18,
        authorId: 4,
        restaurantId: 1,
        overallRating: 4.3,
        foodRating: 4,
        serviceRating: 5,
        ambienceRating: 4,
        valueRating: 4,
        noiseLevel: 2,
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
    reservationsForm: ["Reservation requested is unavailable."],
  },
  
  session: {
    currentUser: {
      id: 1,
      firstName: "John",
      lastName: "Doe",
      email: "john_doe@gmail.com",
      phoneNumber: '(123)456-7890'
    }
  }
}
```