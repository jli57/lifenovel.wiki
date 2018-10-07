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
* `EDIT /api/posts/:postId` - edit a post 
* `DELETE /api/posts/:postId` - delete a post 

### `userRelationships`
