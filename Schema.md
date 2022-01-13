# Database Schema (Postgres)

***
## `users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | primary key, not null     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

***
## `assets`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | primary key, not null     |
| `name`          | string    | indexed, unique, not null |
| `symbol`        | string    | indexed, unique, not null |
| `asset_type`    | boolean   | not null                  |
| `current_price` | float     | not null                  |

***
## `portfolio`

| Column Name         | Data Type | Details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | primary key, not null          |
| `asset_id`          | integer   | indexed, foreign key, not null |
| `owner_id`          | integer   | indexed, foreign key, not null |
| `transaction_type`  | boolean   | not null                       |
| `quantity`          | float     | not null                       |
| `transaction_price` | float     | not null                       |

***
## `watchlist`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | primary key, not null          |
| `user_id`   | integer   | indexed, foreign key, not null |
| `name`      | string    | not null                       |

***
## `watchlist_assets`

| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | primary key, not null          |
| `watchlist_id` | integer   | indexed, foreign key, not null |
| `asset_id`     | integer   | indexed, foreign key, not null |