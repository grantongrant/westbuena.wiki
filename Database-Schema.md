![Database Schema](https://dbdiagram.io/embed/620af80c85022f4ee59359c4)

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