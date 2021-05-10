# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
- `POST /api/session`. - log in. returns current user info
- `DELETE /api/session` - log out

### `users`
- `GET /api/user/:id` - returns the information for a single user
- `POST /api/user/:id` - sign up, returns the information for new user and creates new session
- `PATCH /api/user/:id` - edits current user's info, returns updated user info

Note: Not planning on implementing a user delete function

### `songs`
- `GET /api/songs` - returns index of songs, to be used with discover feed
- `GET /api/user/:user_id/songs` - returns all songs by specific user
- `GET /api/tags/songs` - returns all songs with a specific tag/genre 
- `GET /api/song/:id` - returns the information for a song
- `POST /api/song/:id` - creates a new song, returns information for new song
- `PATCH /api/song/:id` - updates a song, returns information for updated song
- `DELETE /api/song/:id` - deletes a song

Note: `POST`, `PATCH`, `DELETE` methods are only available to the owner of a song.

### `playlists`
- `POST /api/user/playlist` - user creates a playlist
- `PATCH /api/user/playlist/:id` - user edits a playlist
- `DELETE /api/user/playlists/:id` - user deletes a playlist
- `GET /api/user/playlist/:id` - returns information from specific playlist

Note: All routes except `GET`/`POST` require user to be logged in AND owner of playlist

### `likes`
- `POST /api/song/like` - user likes a song
- `DELETE /api/song/like` - user unlikes a song
- `GET /api/user/likes` - show all liked songs by user

Note: All of likes routes require logged in user

### `comment`
- `POST /api/song/comment` - user comments on a song
- `GET /api/song/comments` - show all comments on a specific song

Note: Not building out comment deleting/updating for minimum viable product

### `follow`
- `POST /api/users/:user_id/follow` - follows a user
- `DElETE /api/follow/:id` - user unfollows

Note: Requires current user to be logged in. User's following/follower information will be displayed on their profile through a `GET` route. `GET` route for follow table is superfluous.


Note: Not building out comment deleting/updating for minimum viable product

### `tags`
- `POST /api/tags` - creation of genre's or tags
- `GET /api/tags` - returns list of genre's and tags