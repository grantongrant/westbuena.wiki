![Database Schema](https://docs.google.com/drawings/d/e/2PACX-1vS8hqAEqyzU4QRcxVoYVVyKQokcjEEDUNTK5XPvC1VjAOwDSV2tCX8Fxrbk4sWMbx7wYS-75FAMrZ-m/pub?w=1305&h=696)

## `users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| full_name      | STRING(30)| not null |
| email          | STRING(255)| not null, unique|
| password | STRING(100) | not null |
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
| discount        | INTEGER  | not null, default=0 |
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

## `orders`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| user_id        | INTEGER   | not null, foreign key |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

* `user_id` references `users`

## `order_details`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| order_id       | INTEGER   | not null, foreign key |
| product_id      | INTEGER   | not null, foreign key |
| quantity | INTEGER | not null |
| price | NUMERIC(6,2) | not null |
| sales_tax | NUMERIC(6,2) | not null |
| total | NUMERIC(6,2) | not null |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |

* `order_id` references `orders`
* `product_id` references `products`
