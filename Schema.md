# Database Schema

## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| create_at       | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* user can have many cars
* user can have many bookings 
* user can have many booking_reviews through bookings
* user can have many reviews_authored

## cars

| column_name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| owner_id    | integer   | not null, indexed, foreign key |
| address     | string    | not null                       |
| city        | string    | not null                       |
| state       | string    | not null                       |
| zip_code    | integer   | not null                       |
| longitude   | float     | not null, indexed              |
| latitude    | float     | not null, indexed              |
| year        | integer   | not null                       |
| make        | string    | not null                       |
| model       | string    | not null                       |
| price       | integer   | not null                       |
| description | text      | not null                       |
| mpg         | integer   | not null                       |
| fuel_type   | string    | not null                       |
| doors       | integer   | not null                       |
| seats       | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on owner_id, foreign key
* index on longitude
* index on latitude
* car belongs to an owner
* car can have many bookings
* car can have many reviews through bookings
* car can have many features through car_features

## features 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## car_features

| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| car_id      | integer   | not null, indexed, foreign key |
| feature_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                     |
| updated_at  | datetime  | not null                     |

* index on car_id, foreign key
* index on feature_id, foreign key
* car_feature belongs to a car
* car_feature belongs to a feature

## bookings

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| car_id      | integer   | not null, indexed, foreign key |
| status      | boolean   | not null                       | 
| start_date  | date      | not null, indexed              |
| end_date    | date      | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on user_id, foreign key
* index on car_id, foreign key
* index on start_date
* index on end_date
* booking belongs to a user
* booking belongs to a car
* booking has a host through car
* booking host must approve the booking

## reviews 

| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| reviewable_id  | integer   | not null, index, foreign_key |
| reviewable_type   | string   | not null, index  |
| author_id   | integer   | not null, index, foreign key |
| rating      | integer   | not null                     |
| body        | text      | not null                     |
| created_at  | datetime  | not null                     |
| updated_at  | datetime  | not null                     |

* index on reviewable_id, foreign key (holds references to user and car tables through booking_id assocation)
* index on reviewable_type (validated for inclusion in ["car" or "renter"])
* review belongs to a user(author)