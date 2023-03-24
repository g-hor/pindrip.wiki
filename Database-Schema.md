## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
|---------------------------------------------------------------|
index on `email, unique: true`
index on `session_token, unique: true`
`has_one profile`
`has_many pins`
`has_many boards`
`has_many followers through follows`
`has_many followed_users through follows`

## `profiles`
| **column name** | **data type** | **details**                            |
|-----------------|---------------|----------------------------------------|
| `id`            | bigint        | not null, primary key                  |
| `first_name`    | string        |                                        |
| `last_name`     | string        |                                        |
| `about`         | text          |                                        |
| `pronouns`      | string        |                                        |
| `website`       | string        |                                        |
| `username`      | string        | indexed, unique                        |
| `user_id`       | bigint        | not null, indexed, foreign key, unique |
| `created_at`    | datetime      | not null                               |
| `updated_at`    | datetime      | not null                               |
|--------------------------------------------------------------------------|
index on `username, unique: true`
index on `user_id, unique: true`
`user_id` references `users`
`belongs_to user`

## `pins`

`belongs_to user`
`belongs_to board`

## `boards`

`belongs_to user`
`has_many pins`

## `follows`

