# API Guide

CronLite exposes a Bearer-token REST API. All routes except `/health` require:

```http
Authorization: Bearer <api-key>
```

API keys are namespace-scoped. A key can only see and mutate resources in its namespace.

## Create a Job

```bash
curl -X POST "${CRONLITE_URL}/jobs" \
  -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "daily-report",
    "cron_expression": "0 9 * * *",
    "timezone": "UTC",
    "webhook_url": "https://example.com/hooks/cronlite",
    "webhook_secret": "shared-secret",
    "webhook_timeout_seconds": 30,
    "tags": {
      "env": "prod",
      "team": "ops"
    }
  }'
```

Required fields:

- `name`
- `cron_expression`
- `timezone`
- `webhook_url`

## Job Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/jobs` | Create a job |
| `GET` | `/jobs` | List jobs |
| `GET` | `/jobs/{id}` | Get job details and recent executions |
| `PATCH` | `/jobs/{id}` | Update job fields |
| `DELETE` | `/jobs/{id}` | Delete a job and its data |
| `POST` | `/jobs/{id}/pause` | Pause scheduled execution |
| `POST` | `/jobs/{id}/resume` | Resume scheduled execution |
| `POST` | `/jobs/{id}/trigger` | Trigger an immediate manual execution |
| `GET` | `/jobs/{id}/next-run` | Preview upcoming run times |
| `GET` | `/jobs/{id}/executions` | List executions for a job |

## Filtering Jobs

```bash
curl -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  "${CRONLITE_URL}/jobs?enabled=true&name=report&tag=env:prod"
```

Supported filters:

- `limit`
- `offset`
- `enabled`
- `name`
- repeated `tag=key:value` parameters with AND semantics

## Executions

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/executions/{id}` | Get execution detail |
| `GET` | `/executions/pending-ack` | List completed or failed executions that have not been acknowledged |
| `POST` | `/executions/{id}/ack` | Acknowledge an execution result |

Execution statuses:

- `emitted`
- `in_progress`
- `delivered`
- `failed`

Trigger types:

- `scheduled`
- `manual`

## Schedule Resolution

Resolve natural-language schedules or validate cron expressions:

```bash
curl -X POST "${CRONLITE_URL}/schedules/resolve" \
  -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "every weekday at 9am",
    "timezone": "America/Toronto"
  }'
```

The response contains the cron expression, normalized description, timezone, and next five run times.

## API Keys

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api-keys` | Create a namespace API key |
| `GET` | `/api-keys` | List API keys in the caller namespace |
| `DELETE` | `/api-keys/{id}` | Revoke an API key |

Plaintext API key tokens are returned only once when created.

## OpenAPI

The full OpenAPI 3.0 specification is maintained in [`api/openapi.yaml`](https://github.com/djlord-it/cronlite/blob/develop/api/openapi.yaml).
