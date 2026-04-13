# Task — Manage Tasks & Tasklists

All requests use BOT identity:
```
nyxid proxy request api-lark-bot /open-apis/task/v2/...
```

## Constraints

- `start` must be <= `due` if both are set
- `reminder` and `repeat_rule` require `due` to be set first
- Bot identity cannot add members across tenants
- Times are ISO 8601 or ms timestamp; `YYYY-MM-DD` sets all-day

---

## Create task

```
POST /open-apis/task/v2/tasks
```

Body:
```json
{
  "summary": "Task title",
  "description": "Optional detail",
  "due": { "timestamp": "1745000000000", "is_all_day": false },
  "start": { "timestamp": "1744900000000", "is_all_day": false },
  "members": [{ "id": "ou_xxx", "type": "assignee" }],
  "tasklist_activity_id": "guid-of-tasklist"
}
```

## Update task

```
PATCH /open-apis/task/v2/tasks/{task_id}
```

Body: same fields as create; only include fields to change. Also pass `update_fields` array listing modified field names.

## Complete task

```
POST /open-apis/task/v2/tasks/{task_id}/complete
```

No body required.

## Reopen task

```
POST /open-apis/task/v2/tasks/{task_id}/uncomplete
```

No body required.

## Get task

```
GET /open-apis/task/v2/tasks/{task_id}
```

## List tasks

```
GET /open-apis/task/v2/tasks?page_size=50&page_token=...
```

Returns tasks created by or assigned to the caller.

## Create subtask

```
POST /open-apis/task/v2/tasks/{parent_task_id}/subtasks
```

Body: same as task create.

## List subtasks

```
GET /open-apis/task/v2/tasks/{parent_task_id}/subtasks
```

---

## Assign members

```
POST /open-apis/task/v2/tasks/{task_id}/add_members
```

Body:
```json
{
  "members": [
    { "id": "ou_xxx", "type": "assignee" },
    { "id": "ou_yyy", "type": "follower" }
  ]
}
```

## Remove members

```
POST /open-apis/task/v2/tasks/{task_id}/remove_members
```

Body: same structure as add_members.

---

## Add reminder

```
POST /open-apis/task/v2/tasks/{task_id}/reminders
```

Requires task to have a `due` date set first.

Body:
```json
{ "relative_fire_minute": 30 }
```

`relative_fire_minute`: minutes before due time (e.g., 30 = 30 min before, 0 = at due time, -60 = 60 min after).

## List reminders

```
GET /open-apis/task/v2/tasks/{task_id}/reminders
```

## Delete reminder

```
DELETE /open-apis/task/v2/tasks/{task_id}/reminders/{reminder_id}
```

---

## Create tasklist

```
POST /open-apis/task/v2/tasklists
```

Body:
```json
{ "name": "My Tasklist" }
```

## List tasklists

```
GET /open-apis/task/v2/tasklists
```

## Get tasklist

```
GET /open-apis/task/v2/tasklists/{tasklist_guid}
```

## Update tasklist

```
PATCH /open-apis/task/v2/tasklists/{tasklist_guid}
```

Body: `{ "name": "New name" }` plus `update_fields`.

## Add tasks to tasklist

```
POST /open-apis/task/v2/tasklists/{tasklist_guid}/add_tasks
```

Body:
```json
{ "tasks": [{ "task_guid": "task-id-xxx" }] }
```

## List tasks in tasklist

```
GET /open-apis/task/v2/tasklists/{tasklist_guid}/tasks
```

## Add tasklist members

```
POST /open-apis/task/v2/tasklists/{tasklist_guid}/add_members
```

Body:
```json
{ "members": [{ "id": "ou_xxx", "role": "editor" }] }
```

Roles: `owner`, `editor`, `viewer`.

## Remove tasklist members

```
POST /open-apis/task/v2/tasklists/{tasklist_guid}/remove_members
```

---

## Permissions

| Operation | Scope |
|-----------|-------|
| Create/update/delete task | `task:task:write` |
| Read task | `task:task:read` |
| Create/update/delete tasklist | `task:tasklist:write` |
| Read tasklist | `task:tasklist:read` |
| Add/remove task members | `task:task:write` |
| Add/remove tasklist members | `task:tasklist:write` |
