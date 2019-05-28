# HTML
* GET / StaticPagesController#root

# API Endpoints
## `users`
* `GET /api/users` - returns user info
* `POST /api/users` - sign up a new user

## `sessions`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `albums`
* `GET /api/albums` - returns all albums
* `GET /api/album_id/song_id` - returns a song of an album

## `songs`
* `GET /api/songs` - returns all songs
* `GET /api/songs/:id` - returns a single song

## `playlists`
* `GET /api/playlists` - returns relevant playlists (filtered by data/params)
* `GET /api/playlists/:id` - returns single playlist
* `POST /api/playlists` - creates a new playlist
* `PATCH /api/playlists/:id` - edit a playlist
* `DELETE /api/playlists/:id` - remove a playlist

## `playlist-songs`
* `POST /api/playlist_songs` - adds song to playlist
* `DELETE /api/playlist_songs/:id` - remove song from playlist

## `artists`
* `GET /api/artists` - returns relevant artist (filtered by data/params)
* `GET /api/artists/:id` - returns a single artist
* `GET /api/artist_id/album_id` - returns an album of an artist
* `GET /api/artist_id/album_id/song_id` - returns a song of an album of an artist

## `follows`
* `GET /api/follows` - returns all follows for current user
* `POST /api/follows` - create a new follow for playlist/artist/user
* `DELETE /api/follows/:id` - delete follow for playlist/artist/user