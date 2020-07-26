## Frontend Routes and Components

***

- Root
  - App
    - NavBar
    - (Main Content)
    - Sidebar

These routes will be rendered in the Main Content.

- /
  - Splash(if not logged in)
- /foryou
  - VideoIndex
- /following
  - FollowedVideoIndex
- /login
  - SessionForm
- /signup
  - SessionForm
- /upload
  - VideoUploadForm
- /video/:videoId
  - VideoShow
- /users/:user_id
  - ShowUserProfile