{
  entities: {
    playlists: {
      1: {
        id: 1,
        title: "Shower Songs!",
        user_id: 11,
        songIds: [1, 2]
      },
      2: {
        id: 2,
        title: "Workout Songs",
        user_id: 25,
        songIds: [3, 4, 5]
      },
      3: {
        id: 3,
        title: "EveryDay Its Lit Bro",
        user_id: 11,
        songIds: [6]
      }
    },

    albums: {
      5: {
        id: 1,
        title: "Reputation",
        artist_id: 11,
        release_year: 2017,
        image_url: https://en.wikipedia.org/wiki/Reputation_(Taylor_Swift_album)#/media/File:Taylor_Swift_-_Reputation.png
      },

      8: {
        id: 1,
        title: "Divde",
        artist_id: 12,
        release_year: 2017,
        image_url: https: //upload.wikimedia.org/wikipedia/en/4/45/Divide_cover.png
      },
    },

    songs: {
      1: {
        id: 1,
        album_id: 5,
        artist_id: 4,
        title: 'Love Story',
        length: 3:43,
      },
      4: {
        id: 3,
        album_id: 6,
        artist_id: 8,
        title: 'Castle on a Hill',
        length: 3:45,
      },
    },

    users: {
      11: {
        id: 11,
        username: "david",
        authoredPlaylists: [1, 3],
        img_url: 'will put in a picture of me'
        
      },
      11: {
        id: 11,
        username: "agron",
        authoredPlaylists: [1, 3],
        img_url: 'will put in a picture of agron'
        
      },
    }

    artists: {
      11: {
        id: 11,
        name: "Taylor Swift",
        img_url: 'will put in a picture of Taylor'
        
      },
      11: {
        id: 11,
        name: "Ed Sheeran",
        authoredPlaylists: [1, 3],
        img_url: 'will put in a picture of Ed'
        
      },
    }
  },
  
  //notice current_song is not in entities b/c should be available at all times on any page
  current_song: {
    1: {
      id: 13,
      title: 'Humble',
      artist_id: 8,
      length: 3:45
    }
  },

  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}