# Logged in frontend components
- Root
    - App
      - Nav Top
      - [Main content]
      - Rightbar
        - Analytics
        - Who to follow
        - Likes
        - Download
        - Legal

All content above will render when logged in. Main content is largely tiled music carousel and song 

# If not logged in:
- `/`
    - `Photo Carousel` 
    - `Search bar`
    - `TiledMusicCarousel`


- `/stream` and `/library` redirects to login page

# If logged in
`/` redirects to `/discover`

- `/discover`
  - `NavTop`
  - `Main content`
      - `Tiled music carousel`
      - `Rightbar`
  - `AudioPlayhead`

- `/stream`
  - `NavTop`
  - `Main content`
      - `WaveFormAudio`
  - `RightBar`
      - `UserAnalytics`
      - `WhoToFollow`
      - `UserLikes`
      - `ListeningHistory`
  - `AudioPlayhead`

# Either
- `/username`
  - `NavTop`
  - `Main content`
      - `TileMusicCarousel`
      - `Rightbar`

  - `AudioPlayhead`