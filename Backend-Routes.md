## API Endpoints
### `users`
* `GET /api/users/:id` - return user's profile information (e.g. first/last name, about, pronouns, etc.), boards information, and pins information
* `POST /api/users` - receive information to create a new user account
* `PATCH /api/users/:id` - receive information to edit current user profile
* `DELETE /api/users/:id` - handle request to delete user account

### `session`
* `POST /api/session` - create new session (log in)
* `GET /api/session` - access previous log-in state to restore session
* `DELETE /api/session` - destroy current session (log out)

### `pins`
* `GET /api/pins/:id` - return information for a specific pin (e.g. title, description, etc.)
* `POST /api/pins` - receive information to create a new pin
* `PATCH /api/pins/:id` - receive information to edit a specific pin
* `DELETE /api/pins/:id` - handle request to delete a specific pin

### `boards`
* `GET /api/boards/:id` - return information for a specific board (e.g. name, description, etc.)
* `POST /api/boards` - receive information to create a new board
* `PATCH /api/boards/:id` - receive information to edit a specific board
* `DELETE /api/boards/:id` - handle request to delete a specific board

