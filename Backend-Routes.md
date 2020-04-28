## HTML

+ `GET /StaticPagesController#root`

## API

### `users`

+ `GET /api/users/:id` retrieve specific user information 
+ `POST /api/users` create a new user
+ `PATCH /api/users/:id` update specific user information

### `carts`
+ `GET /api/users/:user_id/:carts/:cart_id` retrieve user's cart
+ `POST /api/users/:user_id/carts/` create user's cart
+ `PATCH /api/users/:user_id/carts/:cart_id` update user's cart
+ `DELETE /api/users/:user_id/carts/:cart_id/` delete user's cart

### `session`

+ `POST /api/session/` create new session
+ `DELETE /api/session/` destroy session

### `stores`

+ `GET /api/stores` return relevant stores (filtered by data/params)
+ `GET /api/stores/:id` retrieve specific store information

### `carts`

+ `GET /api/cart/` return user's cart
+ `POST /api/cart/` create user's cart
+ `PATCH /api/cart/` update user's cart
+ `DELETE /api/cart/` delete user's cart

### `reviews`

+ `GET /api/store/:store_id/reviews/` return store's reviews
+ `POST /api/store/:store_id/reviews/` create store review
+ `PATCH /api/store/:store_id/reviews/:review_id` update store review
+ `DELETE /api/store/:store_id/reviews/:review_id` delete store review


