# MVP List
Soundboard is a clone of Soundcloud - a (mostly) free online audio streaming and music sharing platform. Users can upload and interact with songs that appear on their feeds or an artists profile. This includes a unique feature in which users can post a comment on a specific moment  in an audio stream. 

## 1. Hosting on Heroku (0.5 days)

## 2. User Authentication (1.5 days)
- Users can log in/out using an existing account or register a new account
- User can log in using a demo account to gain access to user only features such as song uploading and commenting
- When signing up, users will be prompted for a unique username and email as well as a valid password. If invalid user input is given, an error will flash on screen and prompt a form resubmission.
- Users will need to be signed in to gain access to features including but not limited to: CRUD operations on songs, commenting on songs, liking songs, following artists, and editing their own user profile.
- User sign up or login will exist within a modal container

## 3. Welcome Page (0.5 days)
 - When a logged out user opens the main page, they will be redirected to a basic welcome page where they will see a Trending page where they will see a grid of pre-selected songs.
- Users will also be prompted to log into an existing account or sign up with a new account

## 4. Songs (2 days)
 - Logged in users will be able to upload and delete songs.
 - Songs will have associated meta-data a songs owner can create/update (title, description, album artwork, etc).
  - Users will be able to stream audio or click on an individual songs page via hyperlink.
 - Playing a song will 

## 5. Playhead (1 day)
 - Playhead at the bottom of page that persists throughout visitation of other pages
 - Play/skip/pause interface
- Playhead will be able to adjust volume and scrub through song

## 5. Like/Comment/Follow (1.5 days)
- Logged in users will be able to like songs
- Users will be able to post comments on songs
- Users will be able to add songs to playlists
- Users will be able to follow other artists
- User pages will show following/followers

## 6. Feed (1.5 days)
 - A user's home will be a selection of curated playlists with a variety of genres nearly identical to splash screen
 - A logged in user's stream will be a feed populated with songs from followed artists
 - A logged in user's Library stream will be a feed populated with their liked songs.
 - A list of following/followers will be accessible on an artist's page as well as a follow button.
- Logged in user's liked songs will be used to populate a Library tab that shows a grid of song components


## 8. Styling and Responsiveness (2 days)
 - Styling will be implemented at basic level throughout project
- This sprint will likely be point in which considerable effort is put into project to making pixel perfect clone.

## 9 Production README (0.5 days)

##Bonus
### Accurate waveform representation
- Songs audio will be parsed into a waveform representation shown in the user's feed
- This will most likely occur through a backend library
###Song search
- User will be able to search through all available playlists/artists/songs on top of UI

