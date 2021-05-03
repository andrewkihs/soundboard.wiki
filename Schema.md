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
- username is unique and indexed
- email is unique and indexed
- session_token is unique and indexed


## Songs
| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| title   | string        | not null, primary key |
| artist | string       |      not null, indexed |
| uploader_id| integer      |      not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |