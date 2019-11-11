# Database Schema

### Users

| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| username        | string        | not null, unique, indexed      |
| display_name    | string        |                     |
| email           | string        | not null, unique, indexed      |
| password_digest | string        | not null                       |
| img_url         | string        | not null                       |
| gender          | string        | not null                       |
| location        | string        | not null                       |
| bio             | text          |                                |
| age             | integer       | not null                       |
| session_token   | string        | not null, unique, indexed      |
| looking_for     | string        | not null, in: ['dating', 'friends'] |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### Passions
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| description     | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### User Passions
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null                       |
| passion_id      | integer       | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### Date Ideas
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| associated_passion | string     | not null                       |
| location        | string        | not null                       |
| time            | datetime      | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### Conversations
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| initiator_id    | integer       | not null, indexed, foreign key |
| receiver_id     | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### Messages
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| sender_id       | integer       | not null, indexed, foreign key |
| receiver_id     | integer       | not null, indexed, foreign key |
| conversation_id | integer       | not null, indexed, foreign key |
| body            | text          |                                |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### Questions
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| question_body   | string        | not null, indexed              |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### Answers
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| answer_body     | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

### User Answers
| Column Name     | Data Type     | Details                        |
| --------------- | ------------- | ------------------------------ |
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null                       |
| question_id     | integer       | not null                       |
| answer_id       | integer       | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |