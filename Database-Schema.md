
## `users`

| Column Name | Data Type | Details                                    |
|-------------|-----------|--------------------------------------------|
| id          | integer   | not null, primary key                      |
| firstName   | varchar   | not null                                   |
| lastName    | varchar   | not null                                   |
| password    | varchar   | not null                                   |
| email       | varchar   | not null, unique                           |
| created_at  | timestamp | not null                                   |
| updated_at  | timestamp | not null                                   |

Relationships:
- One-to-Many: A user can be associated with multiple projects as the owner (referenced by `owner_id` in the "projects" table).
- One-to-Many: A user can be assigned to multiple tasks (referenced by `assigned_to` in the "tasks" table).
- One-to-Many: A user can be the owner of multiple teams (referenced by `owner_id` in the "teams" table).
- Many-to-Many: A user can be part of multiple teams, and a team can have multiple users. This relationship is represented by the "user_team" table, which has foreign key references to both "users" and "teams" tables.

## `projects`

| Column Name | Data Type | Details                                    |
|-------------|-----------|--------------------------------------------|
| id          | integer   | not null, primary key                      |
| owner_id    | integer   | references users(id)                       |
| team_id     | integer   | references teams(id)                       |
| name        | varchar   | not null                                   |
| due_date    | date      |                                            |
| description | varchar   |                                            |
| created_at  | timestamp | not null                                   |
| updated_at  | timestamp | not null                                   |

Relationships:
- One-to-Many: A project has one owner, referenced by `owner_id`, pointing to the "users" table.
- One-to-Many: A project belongs to a team, referenced by `team_id`, pointing to the "teams" table.
- One-to-Many: A project can have multiple tasks associated with it (referenced by `project_id` in the "tasks" table).

## `tasks`

| Column Name  | Data Type | Details                                    |
|--------------|-----------|--------------------------------------------|
| id           | integer   | not null, primary key                      |
| name         | varchar   | not null                                   |
| description  | varchar   |                                            |
| assigned_to  | integer   | references users(id)                       |
| due_date     | date      |                                            |
| completed    | boolean   |                                            |
| project_id   | integer   | references projects(id)                    |
| created_at   | timestamp | not null                                   |
| updated_at   | timestamp | not null                                   |

Relationships:
- One-to-Many: A task can be assigned to a user (referenced by `assigned_to`), pointing to the "users" table.
- One-to-Many: A task belongs to a project (referenced by `project_id`), pointing to the "projects" table.
- One-to-Many: A task can have multiple comments associated with it (referenced by `task_id` in the "task_comments" table).

## `teams`

| Column Name | Data Type | Details                                    |
|-------------|-----------|--------------------------------------------|
| id          | integer   | not null, primary key                      |
| owner_id    | integer   | not null, references users(id)             |
| name        | varchar   | not null                                   |
| created_at  | timestamp | not null                                   |
| updated_at  | timestamp | not null                                   |

Relationships:
- One-to-Many: A team has one owner (referenced by `owner_id`), pointing to the "users" table.
- Many-to-Many: A team can have multiple users, and a user can be part of multiple teams. This relationship is represented by the "user_team" table, which has foreign key references to both "users" and "teams" tables.

## `user_team`

| Column Name | Data Type | Details                                    |
|-------------|-----------|--------------------------------------------|
| user_id     | integer   | references users(id)                       |
| team_id     | integer   | references teams(id)                       |

Relationships:
- Many-to-Many: The "user_team" table represents the association between users and teams. It has foreign key references to both "users" and "teams" tables.

## `task_comments`

| Column Name | Data Type | Details                                    |
|-------------|-----------|--------------------------------------------|
| id          | integer   | not null, primary key                      |
| user_id     | integer   | references users(id)                       |
| task_id     | integer   | references tasks(id)                       |
| comment     | varchar   |                                            |
| created_at  | timestamp | not null                                   |

Relationships:
- One-to-Many: A task comment is associated with a user (referenced by `user_id`), pointing to the "users" table.
- One-to-Many: A task comment is associated with a task (referenced by `task_id`), pointing to the "tasks" table.

These charts represent the tables in your schema, along with their columns and relationships. Remember to adapt the constraints and indexing based on your specific application's needs and performance considerations.