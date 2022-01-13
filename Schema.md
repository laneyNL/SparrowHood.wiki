# Database Schema (Postgres)

***
## `users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | primary key, not null     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `username`        | string    | indexed, unique, not null |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | indexed, unique, not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index and uniqueness constraint on `username` and `session_token`
* user has one portfolio
* user has many watchlists

***
## `assets`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | primary key, not null     |
| `name`          | string    | indexed, unique, not null |
| `symbol`        | string    | indexed, unique, not null |
| `is_stock`      | boolean   | not null                  |
| `current_price` | float     | not null                  |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* index and uniqueness constraint on `name` and `symbol`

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
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on `asset_id` and `owner_id`
* belongs to `owner_id`
* `owner_id` references `users`
* has_many `asset_id`
* `asset_id` references `assets`

***
## `watchlist`

| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | primary key, not null          |
| `user_id`         | integer   | indexed, foreign key, not null |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `user_id`
* belongs to `user_id`
* `user_id` references `users`

***
## `watchlist_assets`

| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | primary key, not null          |
| `watchlist_id` | integer   | indexed, foreign key, not null |
| `asset_id`     | integer   | indexed, foreign key, not null |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `watchlist_id` and `asset_id`
* belongs to `watchlist_id`
* `watchlist_id` references `watchlist`
* has many `asset_id`
* `asset_id` references `assets`