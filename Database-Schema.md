![Database Schema](https://docs.google.com/drawings/d/e/2PACX-1vS8hqAEqyzU4QRcxVoYVVyKQokcjEEDUNTK5XPvC1VjAOwDSV2tCX8Fxrbk4sWMbx7wYS-75FAMrZ-m/pub?w=1305&h=696)

## `users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | primary key, not null |
| username       | VARCHAR(30)| not null, unique|
| email          | VARCHAR(255)| not null, unique|
| hashed_password | VARBINARY | not null |
| profile_picture_url | TEXT |                       |
| bio | VARCHAR(2000) |  |
| rating | INTEGER | default = 0 |
| created_at      | TIMESTAMP      | not null              |
| updated_at      | TIMESTAMP      | not null              |