# Postgres Database Schema
## users
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| session_token | string      |      not null, indexed, unique |
| password_digest | string      |      not null |
| username   | string        | not null, indexed, unique |
| email | string       |      not null, indexed, unique |
| display_name   | string        | not null |
| age | integer      |      not null |
| gender | string      |      not null |
| bio | string      |      |
| city | string      |      |
| country | string      |      |
| first_name | string      |      |
| last_name | string      |      |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`


## songs
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| artist_id | integer       |      not null, indexed, foreign key |
| title   | string        | not null, indexed |
| description   | string        |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on `[:playlist_id, :title] unique: true`
- index on `liker_id`
- `artist_id` references `users`


## Playlists
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| title   | string        | not null, indexed |
| author_id   | integer       | not null, indexed |
| description   | string        |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on `[:title, :author_id]`
- `author_id` references `users` table

## likes
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| liker_id   | integer        | not null, indexed, foreign_key |
| song_id  | integer        | not null, indexed, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on `[:liker_id, :song_id], unique: true`
- `liker_id` references `users` table
- `song_id` references `songs` table

## comments
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| user_id   | integer        | not null, indexed, foreign_key |
| song_id   | integer        | not null, indexed, foreign_key |
| body  | string        | not null |

| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on `user_id`
- index on `song_id`
- `user_id` references `users`
- `songs_id` references `songs`

## follows
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| follower_id   | integer        | not null, indexed, foreign_key |
| followee_id   | integer        | not null, indexed, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on `[:follower_id, :followee_id], unique: true`
- `follower_id` references `users`
- `folowee_id` references `songs`

## tags
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| tag_name   | string       | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## playlist_joins
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| playlist_id   | integer        | not null, indexed, foreign_key |
| song_id   | integer        | not null, indexed, foreign_key |
- `playlist_id` references `playlists`
- `song_id` references `songs` 

## tags_joins
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| tag_id   | integer       | not null, indexed, foreign_key |
| song_id   | integer       | not null, indexed, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
-`tag_id` references `tags`
-`song_id` references `song`

## Bonus
### Polymorphic likes association
- Liking behavior for both playlists/songs will behave the same