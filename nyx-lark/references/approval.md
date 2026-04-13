# Approval — Instances & Tasks

## API Reference

### Get instance
- GET /open-apis/approval/v4/instances/{instance_id}

### Cancel instance
- POST /open-apis/approval/v4/instances/{instance_id}/cancel

### Approve task
- POST /open-apis/approval/v4/tasks/{task_id}/approve

### Reject task
- POST /open-apis/approval/v4/tasks/{task_id}/reject

### Transfer task
- POST /open-apis/approval/v4/tasks/{task_id}/transfer

### Query user tasks
- GET /open-apis/approval/v4/tasks/query
