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
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentIndex`
        * `CommentIndexItem`
      * `CommentForm`
* `/users/:userId`
  * `Profile`
  * `FriendComponent
    * `FriendIndex`
  * `PostComponent`
    * `PostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentIndex`
          * `CommentIndexItem`
        * `CommentForm`
### bonus 

* `/users/:userId/photos`
  * `PhotosIndex`
  * `AlbumsForm`
