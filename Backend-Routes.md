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

### `comments`
* `GET /api/posts/:postId/comments` - returns comments 
* `POST /api/posts/:postId/comments` - create a comment
* `EDIT /api/posts/:postId/comments/:commentId/edit` - edit a comment
* `DELETE /api/posts/:postId/comments/:commentsId` - delete a comment

### `userRelationships`
* `POST /api/userRelationships` - add friend 