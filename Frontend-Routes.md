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
    - `Search bar
    - `Tiled music carousel`


- `/stream` and `/library` redirects to login page

# If logged in
`/` redirects to `/discover`

- `/discover`
  - `NavTop`
  - `Main content`
      - `Tiled music carousel`
      - `Rightbar`
        - `Analytics`
        - `follow suggestions`
        - `likes`
        - `download mobile app buttons`
        - `legal`
  - `Playhead at bottom`
    - `skip, shuffle, forward, repeat icons`
    - `audio playhead`
    - `song information and album art`
    - `like, share, add to playlist icons`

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
    - `skip/shuffle/forward/repeat`
    - `audio playhead`
    - `song information`
    - `like, share, add to playlist`

# Either
- `/username`
  - `NavTop`
  - `Main content`
      - `TileMusicCarousel`
      - `Rightbar`
        - `UserAnalytics`
        - `UserLikes`
        - `Following`
        - `user comments`
        - `download mobile app buttons`
        - `legal`
  - `Playhead at bottom`
    - `skip/shuffle/forward/repeat`
    - `audio playhead`
    - `song information`
    - `like, share, add to playlist`