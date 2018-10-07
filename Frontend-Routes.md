# Frontend Routes 

Our components are organized as follows: 
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer` 

The following routes, defined in `App`, will render components: 
* `/`
  * `Splash`
* `/login`
  * `Sessionform`
* `/signup`
  * `Sessionform`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `Profile`
  * `WallIndex`
    * `WallIndexItem`
* `/posts/new`
  * `PostForm`
* `/posts/:postId/edit`
  * `PostForm`