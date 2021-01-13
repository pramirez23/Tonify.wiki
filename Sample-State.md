```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "paulramirez",
        likedSongIds: [1, 2, 3, 4],
        likedAlbumIds: [2],
        likedArtistIds: [2, 3],
        likedPlaylistIds: [1, 2],
        playlistIds: [2],
        profileImgUrl: "profileImgUrlHere"
      },
      2: {
        id: 2,
        username: "mqu0706",
        likedSongIds: [2, 3],
        likedAlbumIds: [1, 2, 3],
        likedArtistIds: [1],
        likedPlaylistIds: [1, 2],
        playlistIds: [1],
        profileImgUrl: "profileImgUrlHere"
      }
    },
    songs: {
      1: {
        id: 1,
        albumId: 2,
        artistId: 2,
        title: "Yacht (K) [feat. Sik-K)",
        trackNum: 1,
        explicit: false,
        duration: 246
      },
      2: {
        id: 2,
        albumId: 1,
        artistId: 1,
        title: "Whats Poppin",
        trackNum: 13,
        explicit: true,
        duration: 139
      },
      3: {
        id: 3,
        album_id: 3,
        artistId: 1,
        title: "Tyler Herro",
        track_num: 11,
        explicit: true,
        duration: 156
      },
      4: {
        id: 4,
        albumId: 3,
        artistId: 3,
        title: "34 + 35",
        trackNum: 2,
        explicit: true,
        duration: 173
      }
    },
    albums: {
      1: {
        id: 1,
        artistId: 1,
        title: "Thats What They All Say",
        single: false,
        songIds: [2, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18],
        year: 2020,
        genre: "Hip-Hop/Rap",
        duration: 2556,
        albumArtUrl: "albumImageUrlHere"
      },
      2: {
        id: 2,
        artistId: 2,
        title: "Yacht (K) (feat. Sik-K)",
        single: true,
        songIds: [1],
        year: 2017,
        genre: "K-Pop",
        duration: 246,
        albumArtUrl: "albumImageUrlHere"
      },
      3: {
        id: 3,
        artistId: 3,
        title: "Positions",
        single: false,
        songIds: [19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32],
        year: 2020,
        genre: "Pop",
        duration: 2474,
        albumArtUrl: "albumImageUrlHere"
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Jack Harlow",
        bio: "Flaunting sleek flows, nimble wordplay, unpredictable rhyme patterns...",
        verified: true,
        albumIds: [1],
        artistImgUrl: "artistImageUrlHere"
      },
      2: {
        id: 2,
        name: "Jay Park",
        bio: "For over a decade, multi-platinum, Korean-American hip-hop artist Jay Park...",
        verified: true,
        albumIds: [2],
        artistImgUrl: "artistImageUrlHere"
      },
      3: {
        id: 3,
        name: "Ariana Grande",
        bio: "Ariana Grande is perhaps the quintessential pop star of the last half of the 2010s...",
        verified: true,
        albumIds: [3],
        artistImgUrl: "artistImageUrlHere"
      }
    },
    playlists: {
      // note to PM: playlistSongIds refer to the `id` of an instance of `playlist_songs`
      1: {
        id: 1,
        userId: 2,
        name: "Shower Jams",
        description: "Songs to play in the shower!",
        private: false,
        playlistSongIds: [1, 2, 3],
        playlistImgUrl: "playlistImageUrlHere"
      },
      2: {
        id: 2,
        userId: 1,
        name: "Workout Music",
        description: "Get pumped with these essential workout tracks.",
        private: false,
        playlistSongIds: [4, 5, 6],
        playlistImgUrl: "playlistImageUrlHere"
      }
    }
  },
  ui: {
    loading: true/false,
    currentSong: 2,
    currentTime: 0
  },
  errors: {
    session: ["Incorrect username/password combination"],
    searchForm: ["No results found for `${searchTerm}`"],
    playlistForm: ["Playlist name is required"]
  },
  session: { currentUserId: 1 }
}
