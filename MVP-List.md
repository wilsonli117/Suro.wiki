Suro, a Turo clone, is an application where users can rent cars from other users or list their own cars for rent. 

### 1. Host on Heroku (9/21/20, 1 day)

### 2. User Auth (9/22/20, 1 day)

* Users can create a new account
* Users can sign in and out
* Users can use demo account to sign in
* Some features restricted to signed-in users (listing a car, making a booking, writing a review)

### 3. Car Index/Pages (9/25/20, 3 days)

* Cars index page has cars listed and locations of cars(Google Maps API)
* Car show page has pictures and details of car/rental
* Car show page has booking form
* Car show page has location (Google Maps API)

### 4. Car Listing (9/28/20, 1 day)

* Signed-in users can list cars via a form
* Users can upload images of their car on the listing form 
* Users can edit or remove their car listings

### 5. Bookings (9/29/20, 1 day)

* Cars can be booked for one or more days 
* Users can book cars, edit bookings, and cancel bookings (CRUD)
* Users can view their bookings

### 6. Car Search (9/30/20, 1 day)

* All users can search for cars by availability and location(Google Maps API, search will update as user moves map on car index page)
* Users can further filter with other filters(price, make, model, etc.)

### 7. Reviews (10/02/20, 1.5 days) 

* Signed in Users can leave reviews for cars they have booked after the start date of their booking
* Car owners can leave renter reviews for users after the start date of their booking
* Reviews have a rating (0 - 5) and a body
* Cars have a rating (average of all ratings from reviews)
* Users have a rating (average of all ratings from reviews)

### 8. Production README (10/02/20, .5 days)

### 9. BONUS User Profiles

* Users have a profile page 
* User profile page will have location, host reviews, and cars listed if host
* User profile page will have guest reviews if not a host

### 10. BONUS Messaging

* Users who are linked by bookings can message each other

### 11. BONUS Categories 

* Cars are grouped by select categories and locations on front page
* Example: Classics (year < 2000), Convertibles(convertible: true), Tokyo(long in (tokyolong +- 5degrees) && lat in (tokyolat +- 5 degrees), etc...
* Users can select category to view filtered cars index page

