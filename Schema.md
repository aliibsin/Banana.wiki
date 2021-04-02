# PostgreSQL Database Schema

## `users`

| **column_name**     | **data_type** | **details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `username`          | string        | not null, indexed, unique      |
| `email`             | string        | not null, indexed, unique      |
| `password_digest`   | string        | not null                       |
| `session_token`     | string        | not null, indexed, unique      |
| `role`              | string        |                                |
| `pronouns`          | string        |                                |
| `about_me`          | text          |                                |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |


## `teams`

| **column_name**     | **data_type** | **details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `name`              | string        | not null, indexed              |
| `description`       | text          |                                |
| `creator_id`        | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |

* `creator_id` is a foreign key that references the `users` table


## `projects`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed              |
| `description`     | text          |                                |
| `creator_id`      | integer       | not null, indexed, foreign key |
| `team_id`         | integer       | indexed, foreign key           |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `team_id` is a foreign key that references the `teams` table
* `creator_id` is an optional foreign key that references the `users` table


## `tasks`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed              |
| `description`     | text          |                                |
| `due_date`        | datetime      |                                |
| `priority`        | string        |                                |
| `done`            | boolean       | not null                       |
| `creator_id`      | integer       | not null, indexed, foreign key |
| `project_id`      | integer       | indexed, foreign key           |
| `section_id`      | integer       | indexed, foreign key           |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `creator_id` is a foreign key that references the `users` table
* `project_id` is an optional foreign key that references the `projects` table
* `section_id` is an optional foreign key that references the `sections` table


## `sections`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed              |
| `project_id`      | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `project_id` is a foreign key that references the `projects` table


## `users_teams`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `team_id`         | integer       | not null, indexed, foreign key |

* `user_id` is a foreign key that references the `users` table
* `team_id` is a foreign key that references the `teams` table


## `users_tasks`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `task_id`         | integer       | not null, indexed, foreign key |

* `user_id` is a foreign key that references the `users` table
* `task_id` is a foreign key that references the `tasks` table


## `users_projects`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `project_id`      | integer       | not null, indexed, foreign key |

* `user_id` is a foreign key that references the `users` table
* `project_id` is a foreign key that references the `projects` table