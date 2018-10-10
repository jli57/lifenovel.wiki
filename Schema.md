# Essential Tables

## `users`
| Column Name       | Data Type | Details                   | 
| :---------------- | :-------: | :------------------------ |
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `email`           | string    | indexed, unique           |
| `mobile_number`   | string    | indexed, unique           |
| `birth_date`      | date      | not null                  |
| `gender`          | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `first_name`, `last_name`
* index on `email, unique: true`
* index on `mobile_number`, unique: true
* index of `session_token, unique: true`

## `user_relationships`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `user1_id`        | integer   | not null, foreign key, indexed   |
| `user2_id`        | integer   | not null, foreign key, indexed   |
| `type`            | string    | not null, indexed                |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `user1_id, user2_id, unique: true` 
* index on `type`
* `type` column should accept values: `['pending user1', 'pending user2', 'friends', 'removed user1', 'removed user2']`
* Foreign Keys 
  * `user1_id` and `user2_id` refers to `users(id)`

## `posts`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `author_id`       | integer   | not null, foreign key, indexed   |
| `body`            | text      | not null                         |
| `page_id`         | integer   | not null, foreign key, indexed   |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `author_id`
* Foreign Keys
  * `author_id` refers to `users(id)`
  * `page_id` refers to `users(id)`, specifies which user it is being posted to

## `comments`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `author_id`       | integer   | not null, foreign key, indexed   |
| `commentable_id`  | integer   | not null, foreign key, indexed, polymorphic |
| `commentable_type`| string    | not null, foreign key, indexed, polymorphic |
| `body`            | text      | not null                         |
| `parent_id`       | integer   | foreign key, indexed             |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `author_id`
* index on `post_id`
* index on `parent_id`
* Foreign Keys
  * `author_id` refers to `users(id)`
  * `post_id` refers to `posts(id)`

# Bonus Tables

## `likes`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `user_id`         | integer   | not null, foreign key, indexed   |
| `type`            | string    | not null, indexed                |
| `type_id`         | integer   | not null, indexed                |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `user_id, type, type_id, unique: true`
* Foreign Keys
  * `user_id` refers to `users(id)`
  * `type_id` is a polymorphic association that refers to `posts(id) or comments(id)`

## `albums`
| Column Name       | Data Type | Details                          | 
| :---------------- | :-------: | :------------------------------- |
| `id`              | integer   | not null, primary key            |
| `name`            | string    | not null, indexed                |
| `owner_id`        | integer   | not null, indexe                 |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* index on `user_id, name, unique: true`
* Foreign Keys
  * `owner_id` refers to `users(id)`
