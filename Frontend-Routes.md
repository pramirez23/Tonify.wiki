Below is the hierarchy of components:

+ `Root`
  + `App`
    + `SideBar`
      + `main` component will render here
    + `PlayBar`

The following routes are defined in `App` and will render components beside `SideBar` and above `PlayBar` (except for `login`, `signup`, and `/`):

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/search`
  + `SearchBar`
  + `SearchNavBar`
    + `ArtistIndex`
      + `ArtistIndexItem`
    + `AlbumIndex`
      + `AlbumIndexItem`
    + `PlaylistIndex`
      + `PlaylistIndexItem`
    + `GenreIndex`
      + `GenreIndexItem`
+ `/library`
  + `LibraryNavBar`
    + `PlaylistIndex`
      + `PlaylistIndexItem`
    + `ArtistIndex`
      + `ArtistIndexItem`
    + `AlbumIndex`
      + `AlbumIndexItem`
    + `SongIndex`
      + `SongIndexItem`
+ `/playlists/new`
  + `PlaylistForm`
+ `/playlists/:id/edit`
  + `EditPlaylistForm`
+ `/playlists/:id`
  + `PlaylistComponent`
    + `PlaylistSongs`
+ `/albums/:id`
  + `AlbumComponent`
    + `Songs`
    + `MoreAlbums`
+ `/artist/:id`
  + `ArtistComponent`
    + `Photo`
    + `Songs`
    + `Albums`
    + `Playlists`

