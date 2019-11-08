# Database Schema

### Users

| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| username        | string        | not null, unique, indexed      |
| display_name    | string        | indexed                        |
| email           | string        | not null, unique, indexed      |
| password_digest | string        | not null                       |
| img_url         | string        | not null                       |
| location        | string        | not null                       |
| bio             | text          |                                |
| age             | integer       | not null                       |
| session_token   | string        | not null, unique, indexed      |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
