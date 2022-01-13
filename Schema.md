# Database Schema (Postgres)

***
## `users`

***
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

***


***
## `portfolio`

***


***
## `watchlist`

***


***
## `watchlist_assets`

***