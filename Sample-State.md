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
        isStock: true,
        currentPrice: 88.14
      }
    }
    portfolioTransactions: {
      57: {
        id: 57,
        assetId: 77,
        ownerId: 133,
        isPurchase: true,
        quantity: 1.5,
        transactionPrice: 167.11
      }
    }
    watchlist: {
      82: {
        userId: 133,
        name: 'Cryptos Watchlist',
      }
    }
    watchlistAssets: {
      99: {
        watchlistId: 82,
        assetId: 71,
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