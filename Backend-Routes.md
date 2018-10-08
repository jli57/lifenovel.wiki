#Backend Routes

## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`- returns user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns relevant posts
* `POST /api/posts` - create a post
* `PATCH /api/posts/:post_id` - update a post 
* `DELETE /api/posts/:post_id` - delete a post 

### `comments`
* `GET /api/posts/:post_id/comments` - returns comments 
* `POST /api/posts/:post_id/comments` - create a comment
* `PATCH /api/posts/:post_id/comments/:comment_id/edit` - update a comment
* `DELETE /api/posts/:post_id/comments/:comment_id` - delete a comment

### `userRelationships`
* `GET /api/userRelationships` - return user relationships 
* `POST /api/userRelationships` - creates a user relationship 
* `PATCH /api/userRelationships` - update a user relationship  

### `likes`
* `GET /api/likes` - return likes
* `POST /api/likes` - creates a like 
* `DELETE /api/likes/:like_id` - deletes a like

### `albums`
* `GET /api/albums` - return albums
* `POST /api/albums` - create album 
* `DELETE /api/albums/:album_id` - delete album
 