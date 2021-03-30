## PostgreSQL Database Schema

### users

| **column name**   | **data type** |           **details**          |
|-------------------|---------------|--------------------------------|
| id                | integer       | not null, primary key          |
| username          | string        | not null, indexed, unique      |
| email             | string        | indexed, unique                |
| password_digest   | string        | not null                       |
| session_token     | string        | not null, indexed, unique      |
| role              | string        |                                |
| pronouns          | string        |                                |
| about_me          | text          |                                |
| created_at        | datetime      | not null                       |
| updated_at        | datetime      | not null                       |


### teams

|  **column name**  | **data type** |           **details**          |
|-------------------|---------------|--------------------------------|
| id                | integer       | not null, primary key          |
| name              | string        | not null, indexed              |
| description       | text          |                                |
| creator_id        | integer       | not null, indexed, foreign key |
| created_at        | datetime      | not null                       |
| updated_at        | datetime      | not null                       |

* `creator_id` is a foreign key that references the `users` table


### projects

| **column name** | **data type** |           **details**          |
|-----------------|---------------|:------------------------------:|
| id              | integer       | not null, primary key          |
| name            | string        | not null, indexed              |
| description     | text          |                                |
| creator_id      | integer       | not null, indexed, foreign key |
| team_id         | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* `team_id` is a foreign key that references the `teams` table
* `creator_id` is a foreign key that references the `users` table


### tasks

| **column name** | **data type** |           **details**          |
|-----------------|---------------|:------------------------------:|
| id              | integer       | not null, primary key          |
| name            | string        | not null, indexed              |
| description     | text          |                                |
| due_date        | datetime      |                                |
| priority        | string        |                                |
| done            | boolean       | not null                       |
| creator_id      | integer       | not null, indexed, foreign key |
| project_id      | integer       | indexed, foreign key           |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

* `creator_id` is a foreign key that references the `users` table
* `project_id` is an optional foreign key that references the `projects` table