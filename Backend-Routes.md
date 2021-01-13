## HTML
-  `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns all users for search feature
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `songs`
- `GET /api/songs` - returns all songs for search feature
- `GET /api/songs/:id` - shows relevant data for continuous play/status bar

### `albums`
- `GET /api/albums` - returns all albums for search feature
- `GET /api/albums/:id` - returns relevant data for an album's show page

### `artists`
- `GET /api/artists` - returns all artists for search feature
- `GET /api/albums/:id` - returns relevant data for an artist's show page

### `playlists`
- `GET /api/playlists` - returns all playlists for search feature
- `GET /api/playlists/:id` - returns relevant data for a playlist's show page
- `POST /api/playlists/` - create a playlist
- `PATCH /api/playlists/:id` - update a playlist
- `DELETE /api/playlists/:id` - delete a playlist

### `likes`
- `GET /api/likes` - returns all relevant likes 
- `POST /api/likes` - like/add a song, album, artist or playlist to user library
- `DELETE /api/likes/:id` - unlike/remove a song, album, artist or playlist from user library