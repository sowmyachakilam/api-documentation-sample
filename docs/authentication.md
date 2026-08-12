# Authentication

The fictional Orbit Tasks API uses bearer tokens.

Include the token in the `Authorization` request header:

```http
Authorization: Bearer YOUR_TOKEN
```

## Protect tokens

Treat API tokens as secrets.

Do not:

- commit tokens to a repository
- include tokens in screenshots
- place tokens in public examples
- share tokens in chat or email

The examples in this repository use placeholders only.
