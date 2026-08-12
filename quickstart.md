# Quickstart

Create a task with the fictional Orbit Tasks API.

## Base URL

```text
https://api.example.orbittasks.dev/v1
```

This URL is fictional and intentionally non-production.

## Before you begin

You need a fictional API token.

See [Authentication](authentication.md).

## Create a task

Send a `POST` request to `/tasks`.

```bash
curl -X POST "https://api.example.orbittasks.dev/v1/tasks" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Publish onboarding guide",
    "owner": "writer@example.com"
  }'
```

Example response:

```json
{
  "id": "tsk_12345",
  "title": "Publish onboarding guide",
  "owner": "writer@example.com",
  "status": "open"
}
```

## Next steps

- Retrieve a task with `GET /tasks/{taskId}`.
- Review [common errors](errors.md).
