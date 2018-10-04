Schema goes here

## `users`
| Column Name       | Data Type | Details                   | 
| :---------------- | :-------: | :------------------------ |
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `sex`             | string    | not null                  |
| `birthdate`       | date      | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `first_name`, `last_name`
* index on `email, unique: true`
* index of `session_token, unique: true`

## `friends`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `user_id`         | integer   | not null, foreign key, indexed   |
| `friend_id`       | integer   | not null, foreign key, indexed   |
| `accepted`        | boolean   | not null                         |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `user_id`, `friend_id`, unique: true 

## `posts`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `author_id`       | integer   | not null, foreign key, indexed   |
| `body`            | text      | not null                         |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `author_id`

## `comments`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `author_id`       | integer   | not null, foreign key, indexed   |
| `post_id`         | integer   | not null, foreign key, indexed   |
| `body`            | text      | not null                         |
| `parent_id`       | integer   | foreign key, indexed             |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `author_id`
* index on `post_id`
* index on `parent_id`