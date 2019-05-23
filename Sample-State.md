    {
      entities: {
        users: {
          13: {
            id: 13,
            email: 'john_doe@gmail.com',
            firstName: 'John',
            lastName: 'Doe',
            phoneNumber: '(123)456-7890',
            reservations: [11, 9],
            favouriteIds: [1,2,3],
            reviewIds: [2,5]
          }
        }
        restaurants: {
          1: {
            id: 1,
            ownerId: 13,
            name: 'Fig & Olive',
            address: '10 E 52nd Street',
            star: 4,
            city: 'New York',
            state: 'NY',
            zipcode: '10019',
            phone_number: '212-823-9800',
            openTime: '12:00:00',
            closeTime: '22:00:00',
            cuisine: 'Japanese',
            photoIds:[2,5,6],
            reservations: [62,78,99,123],
            reviewIds: [34,98,100]
          }
          // ...more restaurants
        }
        reservations: {
          10: {
            id: 10,
            userId: 12,
            restaurantId: 1,
            time: '18:00:00',
            date: '02/01/2018'
            seats: 2,
          }
          // ...more reservations
        }
        favourites: {
          12: {
            id: 12,
            userId: 11,
            restaurantId: 1,
          }
          // ...more favourites
        }
        reviews: {
          20: {
            id: 20,
            userId: 16,
            restaurantId: 2,
            rating: 5,
            comment: 'OMG!'
          }
          // ...more reviews
        }
      },
  
      ui: {
        loading: true/false
      },
  
      errors: {
        login: ["Incorrect username/password combination"] 
        reservationsForm: ["Invalid reservation"],
      },
  
      session: {
        currentUser: {
          id: 1,
          firstName: "Jiro",
          lastName: "Ono",
          email: "thesushigod@opentable.com",
          phoneNumber: ''
        }
      }
    }