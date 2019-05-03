# **Database Schema**
## **`users`**
| column name     | data type | details  |
| ----------------| --------- | -------- |
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique | 
| `email`           | string    | not null, indexed, unique |         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## **`categories`**
| column name     | data type | details  |
| ----------------| --------- | -------- |
| `id`              | integer   | not null, primary key     |
| `category`        | string    | not null, indexed, unique | 
| `created_at`      | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `category`, unique: true

## **`products`**
| column name     | data type | details  |
| ----------------| --------- | -------- |
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, foreign key |
| `category_id`     | integer   | not null, indexed, foreign key | 
| `title`           | string    | not null, indexed | 
| `description`     | text      | not null                  | 
| `price`           | float     | not null                  |
| `quantity`        | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `user_id`
* index on `[user_id, category_id]`, unique: true
* index on `[user_id, title]`, unique: true
* user_id references users

## **`reviews`**
| column name     | data type | details  |
| ----------------| --------- | -------- |
| `id`              | integer   | not null, primary key     |
| `reviewer_id`     | integer   | not null, indexed, foreign key |
| `product_id`      | integer   | not null, indexed, foreign key | 
| `rating`          | integer   | not null | 
| `review`          | text      |          | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `[reviewer_id, product_id]`, unique: true
* reviewer_id references users
* product_id references products

## **`cart`**
| column name     | data type | details  |
| ----------------| --------- | -------- |
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, foreign key  | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `[user_id]`
* user_id references users

## **`cart_items`**
| column name     | data type | details                   |
| ----------------| --------- | ------------------------- |
| `id`              | integer   | not null, primary key     |
| `cart_id`         | integer   | not null, foreign key     |
| `product_id`      | integer   | not null, foreign key     |
| `quantity`        | integer   | not null                  |
| `total_price`     | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `[cart_id, product_id]`, unique: true
* cart_id references cart
* product_id references product
