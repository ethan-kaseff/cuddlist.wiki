# **Database Schema**

## `users`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| email            | string          | not null, unique          |
| hashed_password  | string.binary   | not null                  |
| first_name       | string          | not null                  |
| last_name        | string          | not null                  |
| pronouns         | string          |                           |

## `cuddlers`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| session_price    | integer         | not null                  |
| travel_price     | integer         | not null                  |
| about_me         | text            | not null                  |
| session_info     | text            | not null                  |
| location         | string          | not null                  |
| user_id          | text            | not null                  |

* `user_id` references `users` table

## `clients`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| phone_number     | integer         |                           |
| user_id          | text            | not null                  |

* `user_id` references `users` table

## `session_requests`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| client_id        | integer         | not null                  |
| cuddler_id       | integer         | not null                  |
| form             | json            | not null                  |
| session_date     | string          | not null                  |
| session_length   | integer         | not null                  |
| location         | string          | not null                  |
| get_out_of_sesh  | text            | not null                  |
| tell_cuddlist    | text            | not null                  |
| questions        | text            | not null                  |
| code_of_conduct  | boolean         | not null                  |
| hear_about_us    | string          | not null                  |


* `client_id` references `clients` table
* `cuddler_id` references `cuddlers` table

***

## `chat_room`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| client_id     | integer   | not null, foreign key |
| cuddler_id    | integer   | not null, foreign key |

* `client_id` references `clients` table
* `cuddler_id` references `cuddlers` table

## `messages`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| sender_id     | integer   | not null, foreign key |
| chat_room_id  | integer   | not null, foreign key |
| content       | text      | not null              |
| time          | string    | not null              |

* `sender_id` references `users` table

# Bonus 

## `notes`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| client_id     | integer   | not null, foreign key |
| cuddler_id    | integer   | not null, foreign key |
| content       | text      | not null              |
| time          | string    | not null              |

* `client_id` references `clients` table
* `cuddler_id` references `cuddlers` table

## `sessions`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| client_id     | integer   | not null, foreign key |
| cuddler_id    | integer   | not null, foreign key |
| total_cost    | integer   | not null              |
| start_date    | datetime  | not null              |

* `client_id` references `clients` table
* `cuddler_id` references `cuddlers` table