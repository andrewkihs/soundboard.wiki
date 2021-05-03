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