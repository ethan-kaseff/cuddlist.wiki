# **Database Schema**

## `Users`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| username         | string          | not null                  |
| email            | string          | not null, unique          |
| hashed_password  | string.binary   | not null                  |

## `Cuddlers`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| first_name       | string          | not null                  |
| last_name        | string          | not null                  |
| pronouns         | string          | not null                  |
| location         | string          | not null                  |
| session_price    | integer         | not null                  |
| travel_price     | integer         | not null                  |
| about_me         | text            | not null                  |
| session_info     | text            | not null                  |
| user_id          | text            | not null                  |

* `user_id` references `Users` table

## `Clients`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| first_name       | string          | not null                  |
| last_name        | string          | not null                  |
| pronouns         | string          | not null                  |
| phone_number     | integer         |                           |
| location         | string          | not null                  |
| user_id          | text            | not null                  |

* `user_id` references `Users` table

## `Session Requests`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| client_id        | integer         | not null                  |
| cuddler_id       | integer         | not null                  |
| session_date     | datetime        | not null                  |
| session_length   | integer         | not null                  |
| location         | string          | not null                  |
| get_out_of_sesh  | text            | not null                  |
| tell_cuddlist    | text            | not null                  |
| questions        | text            | not null                  |
| code_of_conduct  | boolean         | not null                  |
| hear_about_us    | string          | not null                  |
| viewed           | text            | not null                  |
| reached_out      | string          | not null                  |

* `client` references `Clients` table
* `cuddler_id` references `Cuddlers` table

***

# Maybe 

## `Messages`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| client_id     | integer   | not null, foreign key |
| cuddler_id    | integer   | not null, foreign key |
| content       | text      | not null              |
| time.         | datetime  | not null              |

* `client_id` references `Clients` table
* `cuddler_id` references `Cuddlers` table

## `Notes`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| client_id     | integer   | not null, foreign key |
| cuddler_id    | integer   | not null, foreign key |
| content       | text      | not null              |
| time.         | datetime  | not null              |

* `client_id` references `Clients` table
* `cuddler_id` references `Cuddlers` table

## `Bookings`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| client_id     | integer   | not null, foreign key |
| cuddler_id    | integer   | not null, foreign key |
| start_date    | datetime  | not null              |
| end_date      | datetime  | not null              |

* `client_id` references `Clients` table
* `cuddler_id` references `Cuddlers` table

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| user_id       | integer   | not null, foreign key |
| rating        | integer   | not null              |
| plane_id      | integer   | not null, foreign key |

* `user_id` references `Users` table
* `plane_id` references `Planes` table