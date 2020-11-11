```javascript
{
 entities: {
  users: {
    17: {
      id: 17,
      username: 'usiddiki10282',
      name: 'Umarbin Siddiki
    },
    38: {
      id: 38,
      username: 'usiddiki97',
      name: 'Umarbin Alam Siddiki'
    }
  },
  artists: {
    18: {
      id: 18,
      artist: 'Drake',
      albumIds: [10]
    },
    39: {
      id: 39,
      artist: 'The Weekend',
      albumIds: [7]
    }
  },
  albums: {
    19: {
      id:19,
      name: 'Take Care',
      artistId: 18,
      songIds: [21,22,23,24,25,26,27,28,29,30]
    },
    40: {
      id: 40,
      name: 'Starboy',
      artistId: 39,
      songIds: [31,32,33,34,35,36,37,38,39,40]
    }
  },
  playlists: { 
    20: {
      id: 20,
      name: 'Sadboi Hours',
      userId: 17
    },
    41: {
      id: 41,
      name: 'Even More Sadboi Hours',
      userId: 17
    }
  },
  songs: {
    21: {
      id: 21,
      song: 'Underground Kings',
      albumId: 19,
      artistId: 18
    },
    42: {
      id:42,
      song: 'Reminder',
      albumId: 40,
      artistId: 39
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
    playing: true/false
  },
  errors: {
    login: ['Incorrect username or password'],
    search: ['Must be signed in to play content']
  },
  session: {currentUserId: 17}
}
```