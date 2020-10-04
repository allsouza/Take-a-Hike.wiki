# Components

* `Root`
    * `App`
      * `Navbar`
      * `Splash`
      * `Footer`
    * `Auth`
      * `Navbar`
      * `routed components`
      * `footer`
# Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* /
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
    * `TrailIndex`
       * `TrailItem`
       * `ReviewsIndex`
       * `FollowersIndex`
* `/users`
  * `UsersIndex`
* `/trails/new`
    * `TrailForm`
* `trails/:trailId`
     * `TrailShow`
     * `EditTrail` (delete trail here)
* `/review/new`
     * `ReviewForm`
* `/review/:reviewId`
     * `EditReview`
     * `DeleteReview`
