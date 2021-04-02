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
 * `GET /api/projects` - show all project
 * `PATCH /api/projects/:id` - edit project details
 * `DELETE /api/projects/:id` - delete project

### `tasks`
 * `POST /api/tasks` - create new task
 * `GET /api/tasks/:id` - show task details
 * `PATCH /api/tasks/:id` - edit task
 * `DELETE /api/tasks/:id`  - delete task

### `teams`
 * `POST /api/teams` - create new team
 * `GET /api/teams/:id` - show team details
 * `GET /api/teams` - show all teams
 * `PATCH /api/teams/:id` - edit team details
 * `DELETE /api/teams/:id` - delete team