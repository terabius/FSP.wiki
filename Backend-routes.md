# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information 
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `wallet`
+ `GET /api/wallet` - returns relevant wallet
+ `GET /api/wallet/:id` - returns wallet
+ `POST /api/wallet` - creates a wallet
+ `PATCH /api/wallet/:id` - edit a wallet
+ `DELETE /api/wallet/:id` - remove a wallet
