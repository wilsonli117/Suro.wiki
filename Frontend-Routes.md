# Frontend Routes 

* `Root`
    * `App`
        * `NavBar` (will change if a user is logged in ex: Log in/Sign up if no user logged in, ex: will have List a Car and Trips if user 
            logged in)
        * (main component goes here)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash`
    * `SearchBar` that takes location and dates

* `/cars`
    * `CarsIndex`
        * `CarIndexItem` (thumbnail photo with make, model, year, average rating, total trips, price per day)
        * `Map`

* `/cars/:id`
    * `CarComponent`
        * `Photos`
        * `HostComponent`
        * `FeaturesComponent`
        * `BookingForm`
        * `ReviewsComponent`
        * `Map`

* `/cars/new`
    * `CarForm`

* `/cars/:id/edit`
    * `CarEditForm`

* `/users/:id`
    * `ProfileComponent`
    * `ReviewsComponent`
    * `ProfileCarItem` (if user has cars listed)

* `/users/:id/edit`
    * `UserEditForm` (will have a button that allows user to close account)

* `/users/:id/bookings`
    * `BookingsIndex`
        * `BookingIndexItem`
            * `BookingEditForm`
            * `ReviewForm`
    
    