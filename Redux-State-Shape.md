# Redux State Shape

```store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      },
      optionalOrderedList: [],
    },
    singleSong: {
      songData,
      Artist: {
        artistData,
      },
      Album: {},
    },
  },
  playlists: {
    allPlaylists: {
      [playlistId] : {
        playlistData
      },
      optionalOrderedList: [],
    },
    singlePlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
  songPlayer: {
    currentSong: { songData }
    currentPlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
};