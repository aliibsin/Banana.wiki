# Backend Routes
## HTML
 * `GET /` `StaticPagesController#root` - landing

## API Endpoints
### `users`
 * `POST /api/users` - sign up
 * `GET /api/users/:id` - user profile 
 * `PATCH /api/users/:id` - edit user details

### `session`
 * `POST /api/session` - sign in
 * `DELETE /api/session` - sign out

### `projects`
 * `POST /api/projects` - create new project
 * `GET /api/projects/:id` - show project details
 * `GET /api/projects` - show all projects for a user
 * `PATCH /api/projects/:id` - edit project details
 * `DELETE /api/projects/:id` - delete project

### `tasks`
 * `POST /api/tasks` - create new task
 * `GET /api/tasks/:id` - show task details
 * `GET /api/tasks` - show all tasks for user
 * `PATCH /api/tasks/:id` - edit task
 * `DELETE /api/tasks/:id`  - delete task

### `teams`
 * `POST /api/teams` - create new team
 * `GET /api/teams/:id` - show team details
 * `GET /api/teams` - show all teams for a user
 * `PATCH /api/teams/:id` - edit team details
 * `DELETE /api/teams/:id` - delete team

### `sections`
 * `POST /api/sections` - create new section
 * `GET /api/sections` - show all sections for a project
 * `PATCH /api/sections/:id` - edit section name
 * `DELETE /api/sections/:id` - delete section