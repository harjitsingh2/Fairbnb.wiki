# State Shape

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "jdoe@gmail.com"
        firt_name: "Jane",
        last_name: "Doe",
      },
      2: {
        id: 2,
        email: "benwatts@gmail.com"
        firt_name: "Ben",
        last_name: "Watts",
      },
      3: {
        id: 3,
        email: "airbnblover@yes.com"
        firt_name: "Shakira",
        last_name: "Smith",
      },
    },
    listings: {
        1: {
            id: 1,
            host_id: 1,
            name: "Affordable apartment in hip East Village"
            description: "",
            address_line_1: "123 Main St",
            address_line_2: "",
            city: "New York",
            state: "NY",
            zip: "10003",
            num_bedrooms: 3,
            num_beds: 5,
            num_bathrooms: 2,
            nightly_price: 300,
            latitude: 40.731755,
            longitude: -73.988357
        },
        2: {
            id: 2,
            host_id: 3,
            name: "Long term rental in Upper West Side"
            description: "",
            address_line_1: "111 Broadway Ave",
            address_line_2: "",
            city: "New York",
            state: "NY",
            zip: "10024",
            num_bedrooms: 2,
            num_beds: 2,
            num_bathrooms: 1,
            nightly_price: 100,
            latitude: 40.789556,
            longitude: -73.975514
        },
    },
    reservations: {
        1: {
           id: 1, 
           listing_id: 1,
           guest_id: 2,
           num_guests: 5,
           total_nights: 2,
           total_price: 600,
           start_date: "08/07/2023",
           end_date: "08/09/2023"
        },
        2: {
           id: 2, 
           listing_id: 2,
           guest_id: 3,
           num_guests: 2,
           total_nights: 7,
           total_price: 700,
           start_date: "09/07/2023",
           end_date: "09/14/2023"
        }
    },
    reviews: {
        1: {
           id: 1,
           reservation_id: 1,
           body: "This was a really nice place to stay",
           overall_rating: 5,
           cleanliness: 5,
           value: 3,
           communication: 5,
           accuracy: 4
        },
        1: {
           id: 2,
           reservation_id: 2,
           body: "The place was boring. There was not much to do in the area.",
           overall_rating: 2,
           cleanliness: 4,
           value: 5,
           communication: 3,
           accuracy: 3
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username and/or password"],
    reservationForm: ["End date cannot be before start date", "Number of guests cannot be zero or less"],
  },
  session: { currentUserId: 1 }
}
```