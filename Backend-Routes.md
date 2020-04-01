![](https://i.imgur.com/0C6NlVu.jpg)

# Backend Routes
## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
## `Users`
+ `GET /api/users/:id` - Returns user's profile page with list of personally uploaded tracks
+ `POST /api/users` - Sign Up

## `Session`
+ `POST /api/session` - Log In
+ `DELETE /api/session` - Log Out

## `Tracks`
+ `GET /api/tracks` - Returns tracks (filtered by params)
+ `GET /api/tracks/:id` - Returns track
+ `POST /api/tracks` - Creates a track (Upload)
+ `PATCH /api/tracks/:id` - Edits a track
+ `DELETE /api/tracks/:id` - Deletes a track

## `Comments`
+ `GET /api/tracks/:track_id/comments` - Returns comments
+ `POST /api/tracks/:track_id/comments` - Creates a comment
+ `DELETE /api/tracks/:track_id/comments/:id` - Deletes a comment

## `Likes`
+ `POST /api/tracks/:track_id/likes` - Like a track
+ `DELETE /api/tracks/:track_id/likes` - Unlike a track