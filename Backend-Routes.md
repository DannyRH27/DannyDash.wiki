## HTML

+ `GET /StaticPagesController#root`

## API

### `users`

+ `GET /api/users/:id` retriever user information
+ `POST /api/users` create a new user

### `session`

+ `POST /api/session/` create new session
+ `DELETE /api/session/` destroy session

### `stores`

+ `GET /api/stores` index of stores
+ `GET /api/stores/:id` return store

### `carts`

+ `GET /api/cart/` return user's cart
+ `POST /api/cart/` create user's cart
+ `PATCH /api/cart/` update user's cart
+ `DELETE /api/cart/` delete user's cart

### `reviews`

+ `GET /api/store/:store_id/reviews/` return store's reviews

Need to figure out reviews

