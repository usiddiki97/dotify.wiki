## HTML
* ```GET / StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET /api/users``` will only be utilized when searching for users, not its own page
* ```GET /api/users/id``` show a users profile
* ```POST /api/users``` creating an account
* ```DELETE /api/users/id``` deleting you're OWN account

### ```session```
* ```POST /api/session``` logging in
* ```DELETE /api/session``` logging out

### ```songs```
* ```GET /api/songs/id``` retrieves song for playback

### ```albums```
* ```GET /api/albums/id``` album show page

### ```artists```
* ```GET /api/artists/id``` album show page

### ```likedsongs```
* ```PATCH /api/likedsongs/id``` add/remove songs from favorites (only one Liked Songs section)

### ```playlists```
* ```GET /api/playlists``` display all playlists
* ```GET /api/playlists/id``` playlist show page
* ```POST /api/playlists/``` create a playlist
* ```PATCH /api/playlists/id``` edit a playlist
* ```DELETE /api/playlists/id``` delete playlist



