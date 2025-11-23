# API Reference

## Base URL
```
https://api.ai2nlp.com
```

## Authentication

No API key required. Usage is tracked by `machine_id`.

## Rate Limiting

- **Rate Limit:** 10 requests per minute per IP address
- **Response Header:** `X-RateLimit-Remaining`

## Endpoints

### GET /health

Health check endpoint.

**Response:**
```json
{
  "status": "healthy",
  "service": "MAESTRO Dev API",
  "version": "1.0.0",
  "timestamp": "2025-11-23T11:25:07.178663",
  "for": "developers"
}
```

---

### GET /api/samantha/version

Get API version information and setup script download URL.

**Response:**
```json
{
  "version": "1.0.0",
  "download_url": "https://ai2nlp.com/downloads/samantha_setup.py",
  "timestamp": "2025-11-23T11:25:07.239026"
}
```

---

### POST /api/samantha/consult

Get AI-powered development assistance.

**Request Body:**
```json
{
  "user_query": "string (required)",
  "error_log": "string (optional)",
  "machine_id": "string (required)"
}
```

**Parameters:**
- `user_query` - Your question or problem description
- `error_log` - Error messages or stack traces (optional but recommended)
- `machine_id` - Unique identifier for your machine (used for usage tracking)

**Success Response (200):**
```json
{
  "status": "success",
  "response": "AI-generated assistance...",
  "assist_count": 1,
  "assists_remaining": 2,
  "has_unlimited": false,
  "ai_provider": "Claude",
  "timestamp": "2025-11-23T11:25:25.103504"
}
```

**Usage Limit Response (402):**
```json
{
  "status": "limit_reached",
  "message": "You've used all 3 free assists. Upgrade to unlimited for $99/year.",
  "assist_count": 3,
  "assists_remaining": 0,
  "has_unlimited": false,
  "upgrade_url": "https://ai2nlp.com/upgrade"
}
```

**Rate Limit Response (429):**
```json
{
  "error": "Rate limit exceeded",
  "message": "Maximum 10 requests per minute per IP",
  "retry_after": 45
}
```

**Error Response (400/500):**
```json
{
  "error": "Error type",
  "message": "Detailed error message"
}
```

## Response Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Bad Request (invalid parameters) |
| 402 | Payment Required (usage limit reached) |
| 429 | Too Many Requests (rate limit exceeded) |
| 500 | Internal Server Error |

## Headers

### Request Headers
- `Content-Type: application/json` (required for POST)

### Response Headers
- `X-RateLimit-Remaining: <number>` - Requests remaining in current minute
- `X-Assist-Count: <number>` - Total assists used by this machine_id
- `X-Assists-Remaining: <number>` - Free assists remaining (0-3)

## Examples

See [examples.md](examples.md) for code samples in various languages.
