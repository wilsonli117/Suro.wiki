```
{
  entities: {
     cars: {
      19: {
           id: 19,
           ownerId: 1,
           longitude: -122.3423189,
           latitude: 47.6059459,
           year: 2018,
           make: "Ferrari",
           model: "488 Pista Spider",
           price: 711,
           description: "The Pista’s 3.9-liter twin-turbo V-8 shoves 49 more horsepower and 7 more lb-ft of torque than a regular 488GTB and elevates it into the elite club cars with 700-plus horsepower. The figures are appropriately mind-bending: 710 horsepower at 8000 rpm, 568 lb-ft at 3000 rpm, zero to 62 mph in 2.9 seconds, zero to 124 mph in 7.6 seconds, and a top speed of more than 211 mph.",
           mpg: 15,
           fuelType: "Gas",
           doors: 2,
           seats: 2,
           totalTrips: 3,
           featureIds: [8, 16, 20],
           currentBookingIds: [29],
           reviewIDs: [14]
          }
 features: {
       8: {
           id: 8,
           name: "Automatic"
          }
      16: {
           id: 16,
           name: "Bluetooth"
          }
      20: {
           id: 20,
           name: "Convertible"
          }
           },
 bookings: {
      29: {
           id: 29,
           userID: 6,
           hostID: 1,
           carID: 19,
           startDate: "2020-09-15"
           endDate: "2020-09-16"
           totalPrice: 711
          }
           }
  reviews: {
       14: {
           id: 14,
           authorID: 2,
           bookingID: 10,
           carID: 19,
           hostID: 1,
           rating: 5,
           body: "This machine was FAST!"
          }
           }
    users: {
       1: {
           id: 1,
           email: "7rings@gmail.com",
           firstName: "Michael",
           lastName: "Schumacher",
           createAt: "Aug-2019",
           carsOwnedIDs: [1, 7, 91],
           bookingIDs: [92],
           bookingAsHostIDs: [92],
           reviewIDs: [3,7,9]
          },
       6: { 
           id: 6,
           email: "omsici@gmail.com",
           firstName: "Marc",
           lastName: "Sicilio",
           createAt: "Sept-2020",
           carsOwnedIDs: [ ],
           bookingIDs: [92], 
           bookingAsHostIDs: [],
           reviewIDs: []
         }
        }
       },
    ui: {
      modal: "sign-in"
        },
errors: {
      session: ["Invalid Credentials", "Email must include @ symbol", "Password must be at least 6 characters"]
      bookings: ["Those dates are not available for this vehicle"]
        },
      session: { currentUserId: 6 }
}
```