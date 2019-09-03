## `users`

| **column name**           | **data type** | **details**               |
| ------------------------- | ------------- | ------------------------- |
| `id`                      | integer       | not null, primary key     |
| `name`                    | string        | not null                  |
| `email`                   | string        | not null, unique, indexed |
| `password_digest`         | string        | not null                  |
| `session_token`           | string        | not null, unique, indexed |
| `created_at`              | datetime      | not null                  |
| `updated_at`              | datetime      | not null                  |
| `profile_img` [TENTATIVE] |               |                           |                        |

- indexed on `email, unique: true`
- indexed on `session_token, unique: true`

## `tasks`

| **column name**   | **data type** | **details**                        |
| ----------------- | ------------- | ---------------------------------- |
| `id`              | integer       | not null, primary key              |
| `name`            | string        | not null                           |
| `notes`           | text          |                                    |
| `assignee_id`     | integer       | foreign key (User), indexed        |
| `assignee_status` | string        | not null, default: inbox, indexed  |
| `created_at`      | datetime      | not null                           |
| `completed`       | boolean       | default false, values: true, false |
| `completed_at`    | datetime      |                                    |
| `due_on`          | datetime      | indexed                            |
| `start_on`        | datetime      |                                    |
| `modified_at`     | datetime      | not null                           |
| `project_id`      | integer       | not null, foreign key              |
| `workspace_id`    | integer       | not null, foreign key (Workspace)  |
| `parent_task_id`  | integer       | foreign key, indexed               |

- values allowed for assignee_status: inbox, today, upcomning, later
- indexed on `assignee_id`
- indexed on `assignee_status`
- indexed on `due_on`
- indexed on `parent_task_id`

## `projects`

| **column name** | **data type** | **details**                                |
| --------------- | ------------- | ------------------------------------------ |
| `id`            | integer       | not null, primary key                      |
| `color`         | string        | see below                                  |
| `notes`         | text          |                                            |
| `name`          | string        | not null                                   |
| `owner_id`      | integer       | not null, foreign key (User), indexed      |
| `workspace_id`  | integer       | not null, foreign key (Workspace), indexed |
| `due_on`        | datetime      | indexed                                    |
| `start_on`      | datetime      |                                            |
| `layout`        | string        | not null                                   |
| `created_at`    | datetime      | not null                                   |
| `modified_at`   | datetime      | not null                                   |

- indexed on `owner_id`
- indexed on `workspace_id`
- indexed on `due_on`

## `workspaces`

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- indexed on `name, unique: true`

## `workspace_memberships`

| **column name** | **data type** | **details**                      |
| --------------- | ------------- | -------------------------------- |
| `id`            | integer       | null false, primary key          |
| `member_id`     | integer       | null false, foreign key, indexed |
| `workspace_id`  | integer       | null false, foreign key, indexed |
| `is_admin`      | boolean       | values: true, false              |

- indexed on `[member_id, workspac_id], unique: true`

## `tags`

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `color`         | string        | not null              |
| `workspace_id`  | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- indexed on `name, unique: true`
- indexed on `[name, workspace_id], unique: true`

## `taggings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `tag_id`        | integer       | foreign key (Tag), indexed  |
| `task_id`       | integer       | foreign key (Task), indexed |

- indexed on `[tag_id, task_id], unique: true`

## `task_likings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `task_id`       | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |

- indexed on `[task_id, user_id], unique: true`

## `task_followings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `task_id`       | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |

- indexed on `[task_id, user_id], unique: true`

# BONUS

## `comments`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `author_id`     | integer       | foreign key (User), indexed |
| `body`          | text          | not null                    |
| `created_at`    | datetime      | not null                    |
| `modified_at`   | datetime      | not null                    |

- indexed on `author_id`

## `comment_likings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `comment_id`    | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |

- indexed on `[comment_id, user_id], unique: true`

## `tag_followings`

| **column name** | **data type** | **details**                 |
| --------------- | ------------- | --------------------------- |
| `id`            | integer       | not null, primary key       |
| `tag_id`        | integer       | foreign key (Tag), indexed  |
| `user_id`       | integer       | foreign key (User), indexed |

- indexed on `[tag_id, user_id], unique: true`