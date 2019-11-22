## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `GeneralFeedIndex`
    + `GeneralFeedIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `WalletIndex`
    + `WalletIndexItem`
+ `/wallet/new`
  + `WalletForm`
+ `/wallet/:walletId`
  + `WalletShow`
+ `/wallets/:walletId/edit`
  + `WalletForm`