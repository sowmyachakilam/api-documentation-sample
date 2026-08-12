# Errors

The API uses standard HTTP status codes and a consistent fictional error format.

## Error response

```json
{
  "error": {
    "code": "invalid_request",
    "message": "The title field is required."
  }
}
```

## Common status codes

| Status | Meaning | What to do |
|---|---|---|
| 400 | Invalid request | Check the request body and parameters. |
| 401 | Authentication failed | Confirm that the bearer token is present and valid. |
| 404 | Resource not found | Confirm the task ID. |
| 429 | Too many requests | Retry after the interval returned by the service. |
| 500 | Server error | Retry later and record the request ID if provided. |
