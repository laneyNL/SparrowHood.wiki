# Backend Routes

# HTML
* `GET /` - StaticPagesController#root

# API Endpoints
###  `users`
* `GET /api/users/:user_id` - returns specific user data
* `POST /api/users` - create new user
* `GET /api/users/:user_id/portfolio_transactions` - return all portfolio transactions for specific user
* `GET /api/users/:watchlist_id/watchlist` - return all watchlists for specific user

### `assets`
* `GET /api/assets/:asset_id` - return specific asset data

### `portfolio_transactions`
* `POST /api/portfolio_transactions` - create new portfolio transactions

### `watchlist`
* `GET /api/watchlist/:watchlist_id` - return specific watchlist
* `POST /api/watchlist` - create new watchlist
* `DELETE /api/watchlist` - delete watchlist

### `watchlist_assets`
* `POST /api/watchlist_assets` - add to watchlist
* `DELETE /api/watchlist_assets` - delete from watchlist

### `session`
* `POST /api/session` - log user in
* `DELETE /api/session` - log user out