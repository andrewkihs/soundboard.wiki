# Postgres Database Schema
## Users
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
| created_at | datetime | not null |
| updated_at | datetime | not null |
- `username` is unique and indexed
- `email` is unique and indexed
- `session_token` is unique and indexed


## Songs
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| artist_id | integer       |      not null, indexed, foreign key |
| playlist_id | integer       |      not null, indexed, foreign key |
| title   | string        | not null, indexed |
| description   | string        |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `title` is indexed
- `artist_id` references `users`
- `playlist_id` references `playlist`

## Playlists
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| title   | string        | not null, indexed |
| author_id   | integer       | not null, indexed |
| description   | string        |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `title` is indexed
- `author_id` references `users` table

## Likes
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| liker_id   | integer        | not null, indexed, foreign_key |
| song_id  | integer        | not null, indexed, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `liker_id` references `users` table
- `song_id` references `songs` table

## Comments
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| user_id   | integer        | not null, indexed, foreign_key |
| song_id   | integer        | not null, indexed, foreign_key |
| body  | string        | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- `user_id` references `users` table
- `songs_id` references `songs` table

## Bonus
### Polymorphic likes association
- Liking behavior for both playlists/songs will behave the same