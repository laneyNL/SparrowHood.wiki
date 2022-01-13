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
| `buying_power`    | float     | not null                  |

* index and uniqueness constraint on `username` and `session_token`
* `has_many portfolio assets`
* `has_many watchlists`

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
* `has_many portfolio assets`
* `has_many watchlists assets`

***
## `portfolio_assets`

| Column Name         | Data Type | Details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | primary key, not null          |
| `asset_id`          | integer   | indexed, foreign key, not null |
| `owner_id`          | integer   | indexed, foreign key, not null |
| `is_purchase`       | boolean   | not null                       |
| `quantity`          | float     | not null                       |
| `transaction_price` | float     | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on `asset_id` and `owner_id`
* `belongs_to owner`
* `owner_id` references `users`
* `belongs_to assets`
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
* `belongs_to user_id`
* `user_id` references `users`
* `has_many watchlist assets`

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
* `belongs_to watchlist`
* `watchlist_id` references `watchlist`
* `belongs_to asset`
* `asset_id` references `assets`