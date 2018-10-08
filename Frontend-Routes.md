# Frontend Routes 

The components are organized as follows: 
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer` 

The following routes, defined in `App`, will render components: 
* `/`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `Profile`
  * `PostIndex`
    * `PostIndexItem`
* `/posts/new`
  * `PostForm`
* `/posts/:postId/edit`
  * `PostForm`
* `/posts/:postId/comments/new`
  * `CommentForm`
* `/posts/:postId/comments/:commentId/edit`
  * `CommentForm`

### bonus 

* `/albums/:albumId`
  * `Album`