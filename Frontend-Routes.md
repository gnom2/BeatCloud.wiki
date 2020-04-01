![](https://i.imgur.com/0C6NlVu.jpg)

# Frontend Routes
## Components
- Root
  - App
     - `NavBar`
     - `Main Component`
     - `Footer`
## Routes
- `/`
  - Splash
- `/login`
  - SessionForm
- `/signup`
  - SessionForm
- `/discover`
  - TracklistIndex (Randomized)
    - TracklistItem
- `/users/:userId`
  - ProfileComponent
  - TracklistIndex
- `/tracks/upload`
  - TrackForm
- `/tracks/:trackId`
  - TrackShow
- `/stream`
  - TracklistIndex (Order by date [DESC])

## Bonus Routes
- `/users/library`
  - LikeIndex
  - TracklistIndex (Personal followed)


