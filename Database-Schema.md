### **`users`**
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

### `carts`
| column_name         | data type     |       details                  |
| :-------------      |:-------------:| :-----                         |
| `id`                | integer       | not null, primary key          |
| `contents`          | json          | not null                       |
| `status`            | ENUM          | not null                       |
| `customer_id`       | integer       | not null, indexed, foreign key |
| `restaurant_id`     | integer       | not null, indexed, foreign key |    
| `created_at`        | datetime      | not null                       |  
| `updated_at`        | datetime      | not null                       |

+ `customer_id` references `users`
+ `restaurant_id` references `restaurants`
+ index on `restaurant_id`
+ index on `customer_id`
+ `status` could be `pending, completed, or cancelled`


### `restaurants`
| column_name         | data type     |       details             |
| :-------------      |:-------------:| :-----                    |
| `id`                | integer       | not null, primary key     |
| `name`             | string        | not null, indexed, unique |
| `description`       | text          |                           |  
| `address`           | text          | not null                  |
| `status`            | ENUM          | not null                  |
| `coordinate`        | point         | not null, indexed         |
| `created_at`        | datetime      | not null                  |  
| `updated_at`        | datetime      | not null                  |

+ index on `name`
+ status could be `created, active, inactive`

### `menus`
| column_name         | data type     |       details                  |
| :-------------      |:-------------:| :-----                         |
| `id`                | integer       | not null, primary key          |
| `title`             | string        | not null                       |
| `items`              | json          | not null                       |
| `rank`              | integer       | not null                       |
| `restaurant_id`     | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

+ index on `[restaurant_id, rank]`
+ `restaurant_id` references `restaurants`
+ index on `restaurant_id`

### `menu_items`
| column_name         | data type     |       details                  |
| :-------------      |:-------------:| :-----                         |
| `id`                | integer       | not null, primary key          |
| `menu_id`           | integer       | not null, foreign key          |
| `item_id`           | integer       | not null, foreign key          |
| `rank`              | integer       | not null                       |
| `restaurant_id`     | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

+ index on `[menu_id, item_id] unique: true`
+ index on `[menu_id, rank] unique: true`


### `items`
| column_name         | data type     |       details                  |
| :-------------      |:-------------:| :-----                         |
| `id`                | integer       | not null, primary key          |
| `name`              | string        | not null, indexed              |
| `price`             | float         | not null                       |
| `restaurant_id`     | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |  
| `updated_at`        | datetime      | not null                       |

+ index on `[restaurant_id, name] unique: true`

### `categories`
| column_name         | data type     |       details             |
| :-------------      |:-------------:| :-----                    |
| `id`                | integer       | not null, primary key     |
| `category_title`    | string        | not null, indexed, unique |
| `created_at`        | datetime      | not null                  |  
| `updated_at`        | datetime      | not null                  |

+ index on `category_title unique: true`

### `restaurant_categories`
| column_name         | data type     |       details             |
| :-------------      |:-------------:| :-----                    |
| `id`                | integer       | not null, primary key     |
| `restaurant_id`     | string        | not null, indexed, unique |
| `category_id`       | string        | not null, indexed, unique |
| `created_at`        | datetime      | not null                  |  
| `updated_at`        | datetime      | not null                  |

+ index on `[:restaurant_id, category_id], unique: true`
+ index on `[:category_id, :restaurant_id]`

### `reviews`
| column_name         | data type     |       details                   |
| :-------------      |:-------------:| :-----                          |
| `id`                | integer       | not null, primary key           |
| `user_id`           | integer       | not null, indexed, foreign key  |
| `restaurant_id`     | integer       | not null, indexed, foreign key  |
| `rating`            | integer       | not null, indexed               |
| `content`           | text          |                                 |
| `created_at`        | datetime      | not null, indexed               |  
| `updated_at`        | datetime      | not null                        |

+ index on `[user_id, restaurant_id]`
+ index on `user_id`
+ index on `restaurant_id`
+ index on `rating`
+ index on `created_at`
