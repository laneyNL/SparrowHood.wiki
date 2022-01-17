Sample State

***

```javascript
{
  entities: {
    users: {
      17: {
        id: 17,
        username: 'blue_jay',
        buyingPower: 271.79,
      },
      58: {
        id: 58,
        username: 'hummingbird',
        buyingPower: 33.89,
      },
      133: {
        id: 133,
        username: 'swift_starling',
        buyingPower: 713.88,
      }
    }
    assets: {
      71: {
        name: 'Pear',
        symbol: 'PER',
        is_stock: true,
        current_price: 88.14
      }
    }
    portfolio_transactions: {
      57: {
        id: 57,
        asset_id: 77,
        owner_id: 133,
        is_purchase: true,
        quantity: 1.5,
        transaction_price: 167.11
      }
    }
    watchlist: {
      82: {
        user_id: 133,
        name: 'Cryptos Watchlist',
      }
    }
    watchlist_assets: {
      99: {
        watchlist_id: 82,
        asset_id: 71,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ['Username or password is incorrect'],
    assetForm: ['Insufficient funds']
  },
  session: { currentUserId: 133 }
}


```