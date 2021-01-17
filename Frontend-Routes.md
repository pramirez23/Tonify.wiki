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
    + `SearchForm`
  + `SearchNavBar`
    + `SearchTabs`
  + `/search/query`
    + `SearchResultsIndex`
      + `SearchResultItem`
  + `/search/artists`
      + `ArtistIndex`
        + `ArtistIndexItem`
  + `/search/albums`
      + `AlbumIndex`
        + `AlbumIndexItem`
  + `/search/playlists`
      + `PlaylistIndex`
        + `PlaylistIndexItem`
  + `/search/genres`
      + `GenreIndex`
        + `GenreIndexItem`
+ `/library`
  + `LibraryNavBar`
    + `LibraryTabs`
  + `/library/playlists`
    + `PlaylistIndex`
      + `PlaylistIndexItem`
  + `/library/artists`
    + `ArtistIndex`
      + `ArtistIndexItem`
  + `/library/albums`
    + `AlbumIndex`
      + `AlbumIndexItem`
  + `/library/songs`
    + `SongIndex`
      + `SongIndexItem`
+ `/playlists/new`
  + `PlaylistForm`
+ `/playlists/:id/edit`
  + `EditPlaylistModal`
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

