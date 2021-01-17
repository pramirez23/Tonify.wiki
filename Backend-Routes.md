## HTML
-  `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `songs`
- `GET /api/songs/:id` - shows relevant data for artist/album/playlist show page and continuous play bar

### `albums`
- `GET /api/albums/:id` - returns relevant data for an album's show page

### `artists`
- `GET /api/albums/:id` - returns relevant data for an artist's show page

### `playlists`
- `GET /api/playlists` - returns the list of playlists that belongs to the `currentUser`
- `GET /api/playlists/:id` - returns relevant data for a playlist's show page
- `POST /api/playlists/` - create a playlist
- `PATCH /api/playlists/:id` - update a playlist
- `DELETE /api/playlists/:id` - delete a playlist

### `likes`
- `POST /api/likes` - like/add a song, album, artist or playlist to user library
- `DELETE /api/likes/:id` - unlike/remove a song, album, artist or playlist from user library