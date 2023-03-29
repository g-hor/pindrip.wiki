## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `username`        | string        | indexed, unique           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email, unique: true`  
* index on `username, unique: true`  
* index on `session_token, unique: true`  
* `has_one profile`  
* `has_many pins`  
* `has_many boards`  
* `has_many followers`   
* `has_many followings`  

## `profiles`
| **column name** | **data type** | **details**                            |
|-----------------|---------------|----------------------------------------|
| `id`            | bigint        | not null, primary key                  |
| `first_name`    | string        |                                        |
| `last_name`     | string        |                                        |
| `about`         | text          |                                        |
| `pronouns`      | string        |                                        |
| `website`       | string        |                                        |
| `avatar`        | string        |                                        |
| `user_id`       | bigint        | not null, indexed, foreign key, unique |
| `created_at`    | datetime      | not null                               |
| `updated_at`    | datetime      | not null                               |

* index on `user_id, unique: true`  
* `user_id` references `users`  
* `belongs_to user`  

## `pins`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `title`         | string        |                                |
| `description`   | text          |                                |
| `website_url`   | string        |                                |
| `user_id`       | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `user_id`
* `belongs_to user`
* `has_many boards through board_pins`

## `boards`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `name`          | string        |                                |
| `description`   | string        |                                | 
| `user_id`       | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `user_id`
* `belongs_to user`
* `has_many pins through board_pins`

## `follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `follower_id`   | bigint        | not null, indexed, foreign key |
| `following_id`  | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `follower_id`
* index on `following_id`
* index on `[:follower_id, :following_id], unique: true`
* `belongs_to user`

## `board_pins`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `board_id`      | bigint        | not null, indexed, foreign key |
| `pin_id`        | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `board_id`
* index on `pin_id`
* index on `[:board_id, :pin_id], unique: true`
* `belongs_to pin`
* `belongs_to board`
