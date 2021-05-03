# Postgres Database Schema

| Column Name     | Data Type | Details      |  
| ----------- | ----------- | ----------- |
|id      | integer       | not null, primary key |
| title   | string        | not null, primary key |
| artist | string       |      not null, indexed |
| uploader_id| integer      |      not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |