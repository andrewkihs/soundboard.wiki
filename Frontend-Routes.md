# Logged in frontend components
- Root
    - App
      - Nav Top
      - [MainContent]
      - Rightbar
        

All content above will render when logged in. Main content is largely tiled music carousel and song 

# If not logged in:
- `/`
    - `SplashPhotoCarousel` 
    - `SearchBar`
    - `TiledMusicCarousel`


- `/stream` and `/library` redirects to login page

# If logged in
`/` redirects to `/discover`

- `/discover`
  - `NavTop`
  - `MainContent`
      - `TiledAlbumCarousel`
      - `Rightbar`
  - `AudioPlayhead`

- `/stream`
  - `NavTop`
  - `MainContent`
      - `WaveFormAudio`
  - `RightBar`
  - `AudioPlayhead`

# Either
- `/username`
  - `NavTop`
  - `MainContent`
      - `TileAlbumCarousel`
      - `RightBar`

  - `AudioPlayhead`