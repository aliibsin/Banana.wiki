## PostgreSQL Database Schema

### users

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | indexed, unique           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `role`            | string        |                           |
| `pronouns`        | string        |                           |
| `about_me`        | text          |                           |

### teams

