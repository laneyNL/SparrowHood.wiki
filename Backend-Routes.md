# Backend Routes

***
# HTML
* `GET /` - StaticPagesController#root

# API
###  `users`
* `GET /api/users/:id` - returns specific user data
* `POST /api/users` - create new user
* `GET /api/users/:id/portfolio_assets` - return all portfolio assets for specific user
* `GET /api/users/:id/watchlist` - return all watchlists for specific user

### `assets`
* `GET /api/assets` - returns all assets
* `GET /api/assets/:id` - return specific asset data

### `portfolio_assets`
* `POST /api/portfolio_assets` - create new portfolio asset

### `watchlist`
* `GET /api/watchlist/:id` - return specific watchlist
* `POST /api/watchlist` - create new watchlist
* `DELETE /api/watchlist` - delete watchlist

### `watchlist_assets`
* `POST /api/watchlist_assets` - add to watchlist
* `DELETE /api/watchlist_assets` - delete from watchlist