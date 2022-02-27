![Database Schema](https://westbuena.s3.us-east-2.amazonaws.com/wbdatabase.png)

## `users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| full_name      | STRING(40)| not null |
| email          | STRING(255)| not null, unique|
| hashed_password | STRING(1000) | not null |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

## `address_book`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| user_id            | INTEGER   | not null, foreign key |
| full_name      | STRING(30)| not null |
| address_line1  | STRING(100) | not null |
| address_line2  | STRING(50) | not null |
| city           | STRING(50) | not null |
| state          | STRING(20) | not null |
| zip            | INTEGER    | not null |
| default_shipping  | BOOLEAN | not null, default=False |
| default_billing  | BOOLEAN | not null, default=False |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

* `user_id` references `users`

## `products`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| name             | STRING(100)   | not null, unique |
| category_id    | INTEGER | not null, foreign key |
| attributes     | STRING(255) | not null |
| original_price  | NUMERIC(6,2) | not null |
| discount        | BOOLEAN  | not null, default=False |
| final_price     | NUMERIC(6,2) | not null |
| image_url1 | STRING(500) | not null |
| image_url2 | STRING(500) | not null |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

* `category_id` references `categories`

## `categories`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| name             | STRING(100)   | not null, unique |
| title          | STRING(100) | not null |

## `cart_items`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| user_id        | INTEGER   | not null, foreign key |
| product_id          | INTEGER| not null, foreign key|
| quantity | INTEGER | not null |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

* `user_id` references `users`
* `product_id` references `products`

## `order_details`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| user_id | INTEGER | not null, foreign key
| product_id      | INTEGER   | not null, foreign key |
| quantity | INTEGER | not null |
| price | STRING(20) | not null |
| sales_tax | STRING(20) | not null |
| total | STRING(20) | not null |
| delivered | BOOLEAN | not null, default=False|
| returned | BOOLEAN | not null, default=False|
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

* `user_id` references `users`
* `product_id` references `products`

## `favorites`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| user_id             | INTEGER   | not null, foreign key |
| product_id          | INTEGER | not null, foreign key|

* `user_id` references `users`
* `product_id` references `products`
