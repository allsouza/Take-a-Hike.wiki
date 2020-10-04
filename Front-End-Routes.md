Components are organized as follows:

* `Root`
    * `App`
      * `Navbar`
      * `Footer`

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
* `/trail/new`
    * `TrailForm`
* `Trails/:trailId`
     * `TrailShow`
* `Trails:trailId`
     * `CompleteQuestForm`
* `/review/new`
     * `ReviewForm`
