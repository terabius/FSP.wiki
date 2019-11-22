```js
{
  entities: {
    assets_in_wallet: {
      1: {
        id: 1,
        name: "BTC",
        qte:"1.1"; 
      },
      2: {
        id: 2,
        name: "XTC",
        qte:"1.4"; 
      },
      3: {
        id: 3,
        name: "CAR",
        qte:"5.1"; 
      }
    },
    users_info: {
      11: {
        id: 11,
        username: "blue_macaw",
        walletId: 3, 
        watchListId: 11,       
      },
    },
    assets_in_watchlist: {
      1: {
        id: 1,
        name: "BTC",
        qte:"1.1"; 
      },
      2: {
        id: 2,
        name: "XTC",
        qte:"1.4"; 
      },
      3: {
        id: 3,
        name: "CAR",
        qte:"5.1"; 
      }
    },,
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```