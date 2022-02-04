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
        lastName: 'Blue',
        firstName: 'Jay'
      }
    }
    assets: {
      details: {
        'DIS': {
          symbol: 'DIS',
          name: 'The Walt Disney Company',
          MarketCapitalization: 260272200000,
          description: 'description text'
        }
      },
      full: {
        {
          2021-01-12: {
            open: 100.24,
            close: 124.64
          }
        }
      },
      interval: {
        2021-01-15 11:45:00: {
            open: 90.14,
            close: 200.10
          }
      }
    }
    portfolioTransactions: {
      data: {
        57: {
          id: 57,
          assetId: 77,
          ownerId: 133,
          isPurchase: true,
          quantity: 1.5,
          transactionPrice: 167.11
        }
      },
      interval: '1 year',
      symbols: {
        DIS: {
          quantity: 10,
          averagePrice: 120.53
        }
      }
    }
    watchlist: {
      82: {
        id: 82
        userId: 133,
        name: 'Cryptos Watchlist',
        icon: '&#128048;',
        assets: [
          83: {
            symbol: 'AMC',
            id: 83
          }
        ]
      }
    }
    watchlistAssets: {
      99: {
        watchlistId: 82,
        assetId: 71,
      }
    }
  },
  search: {
    DI: [
      {
        symbol: 'DIS',
        name: 'The Walt Disney Company'
      }
    ]
  },
  ui: {
    modal: true/false
  },
  errors: {
    session: ['Username or password is incorrect'],
    asset: ['Invalid API call'],
    transaction: ['Insufficient funds'],
    watchlist: ['Watchlist does not exist']
  },
  session: { id: 133 }
}


```