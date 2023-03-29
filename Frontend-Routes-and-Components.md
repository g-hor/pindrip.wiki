## Frontend Routes and Components

### 

### When the user **is not** logged in: 
* `/`
  * `NavBar`
  * `Splash`
  * `SessionForm`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

### When the user **is** logged in: 
* `/`
  * `NavBar` 
  * `PinIndex`
  * `PinIndexItem` 
* `/users/:username`
  * `Profile`
    * `FollowButton`
    * `BoardIndex`
* `/users/:username/:boardName`
  * `BoardIndexItem`
    * `PinIndexItem`
* `/pins/new`
  * `NewPinForm`
* `/pins/:pinId`
  * `PinShow`
* `/pins/:pinId/edit`
  * `EditPinForm`
