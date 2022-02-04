# Database Schema (Postgres)

## `users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | primary key, not null     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `username`        | string    | indexed, unique, not null |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | indexed, unique, not null |
| `buying_power`    | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username` and `session_token`
* `has_many portfolio_transactions`
* `has_many watchlists`

## `portfolio_transactions`

| Column Name         | Data Type | Details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | primary key, not null          |
| `asset_symbol`      | string    | indexed, foreign key, not null |
| `owner_id`          | integer   | indexed, foreign key, not null |
| `is_purchase`       | boolean   | not null                       |
| `quantity`          | float     | not null                       |
| `transaction_price` | float     | not null                       |
| `current_total`     | float     | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on `asset_symbol` and `owner_id`
* `belongs_to owner`
* `owner_id` references `users`

## `watchlist`

| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | primary key, not null          |
| `user_id`         | integer   | indexed, foreign key, not null |
| `name`            | string    | not null                       |
| `icon`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `user_id`
* `belongs_to user_id`
* `user_id` references `users`
* `has_many watchlist_assets`

## `watchlist_assets`

| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | primary key, not null          |
| `watchlist_id` | integer   | indexed, foreign key, not null |
| `asset_symbol` | string    | indexed, not null              |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `watchlist_id`
* `belongs_to watchlist`
* `watchlist_id` references `watchlist`