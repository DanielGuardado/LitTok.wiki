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
  - (on tik tok navigating to the users can be done by adding the @username at the end of the / is that something i should implement here or just do in a seperate route like the example below of /users/:username)
- /foryou
  - VideoIndex
- /login
  - SessionForm
- /logout
  - SessionForm
- /upload
  - VideoUploadForm
- /video/:videoId
  - VideoShow
- /users/:username
  - ShowUserProfile