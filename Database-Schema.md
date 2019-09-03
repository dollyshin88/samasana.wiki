## `users`

| **column name**   | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null              |
| `email`           | string        | not null, indexed     |
| `password_digest` | string        | not null              |
| `session_token`   | string        | not null              |
| `created_at`      | datetime      | not null              |
| `updated_at`      | datetime      | not null              |


## `tasks`

| **column name**   | **data type** | **details**                           |
| ----------------- | ------------- | ------------------------------------- |
| `id`              | integer       | not null, primary key                 |
| `name`            | string        | not null                              |
| `notes`           | text          |                                       |
| `assignee_id`     | integer       | foreign key (User), indexed           |
| `assignee_status` | string        | values: inbox, today, upcoming, later |
| `created_at`      | datetime      | not null                              |
| `completed`       | boolean       | default false, values: true, false    |
| `completed_at`    | datetime      |                                       |
| `due_on`          | datetime      |                                       |
| `start_on`        | datetime      |                                       |
| `modified_at`     | datetime      | not null                              |
| `project_id`      | integer       | not null, foreign key                 |
| `workspace_id`    | integer       | not null, foreign key (Workspace)     |
| `parent_task_id`  | integer       | foreign key                           |


## `projects`

| **column name** | **data type** | **details**                       |
| --------------- | ------------- | --------------------------------- |
| `id`            | integer       | not null, primary key             |
| `color`         | string        | values: see below                 |
| `notes`         | text          |                                   |
| `name`          | string        | not null                          |
| `owner_id`      | integer       | not null, foreign key (User)      |
| `workspace_id`  | integer       | not null, foreign key (Workspace) |
| `due_on`        | datetime      |                                   |
| `start_on`      | datetime      |                                   |
| `layout`        | string        | not null                          |
| `created_at`    | datetime      | not null                          |
| `modified_at`   | datetime      | not null                          |

* values allowed for color: dark-pink, dark-green, dark-blue, dark-red, dark-teal, dark-brown, dark-orange, dark-purple, dark-warm-gray, light-pink, light-green, light-blue, light-red, light-teal, light-yellow, light-orange, light-purple, light-warm-gray


## `workspaces`

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |


## `workspace_memberships`

| **column name** | **data type** | **details**             |
| --------------- | ------------- | ----------------------- |
| `id`            | integer       | null false, primary key |
| `member_id`     | integer       | null false, foreign key |
| `workspace_id`  | integer       | null false, foreign key |
| `is_admin`      | boolean       | values: true, false     |


## `tags`

| **column name** | **data type** | **details**                  |
| --------------- | ------------- | ---------------------------- |
| `id`            | integer       | not null, primary key        |
| `name`          | string        | not null, indexed            |
| `color`         | string        | not null                     |
| `workspace_id`  | string        | not null, foreign key        |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |


## `taggings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `tag_id`        | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |


## `task_likings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `task_id`       | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |


## `task_followings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `task_id`       | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |


***

# Bonus Scope

## `comments`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `author_id`     | integer       | foreign key (User), indexed |
| `body`          | text          | not null                    |
| `created_at`    | datetime      | not null                    |
| `modified_at`   | datetime      | not null                    |


## `comment_likings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `comment_id`    | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |


## `tag_followings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `task_id`       | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |

