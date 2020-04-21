### `Users`
| column_name         | data type     |       details             |
| :-------------      |:-------------:| :-----                    |
| `id`                | integer       | not null, primary key     |
| `username`          | string        | not null, indexed, unique |
| `email`             | string        | not null, indexed, unique |  
| `password_digest`   | string        | not null                  |
| `session_token`     | string        | not null, indexed, unique |
| `created_at`        | datetime      | not null                  |  
| `updated_at`        | datetime      | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

### `Carts`
| column_name         | data type     |       details                  |
| :-------------      |:-------------:| :-----                         |
| `id`                | integer       | not null, primary key          |
| `body`              | string        | not null                       |
| `customer_id`           | integer       | not null, indexed, foreign key |  
| `created_at`        | datetime      | not null                       |  
| `updated_at`        | datetime      | not null                       |

+ `customer_id` references `users`
+ index on `customer_id`

### `Restaurants`
| column_name         | data type     |       details             |
| :-------------      |:-------------:| :-----                    |
| `id`                | integer       | not null, primary key     |
| `username`          | string        | not null, indexed, unique |
| `email`             | string        | not null, indexed, unique |  
| `password_digest`   | string        | not null                  |
| `session_token`     | string        | not null, indexed, unique |
| `created_at`        | datetime      | not null                  |  
| `updated_at`        | datetime      | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

### `Menus`
| column_name         | data type     |       details                  |
| :-------------      |:-------------:| :-----                         |
| `id`                | integer       | not null, primary key          |
| `body`              | string        | not null                       |
| `restaurant_id`     | integer       | not null, indexed, foreign key |  
| `created_at`        | datetime      | not null                       |  
| `updated_at`        | datetime      | not null                       |

+ `restaurant_id` references `restaurants`
+ index on `restaurant_id`