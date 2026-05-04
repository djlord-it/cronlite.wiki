# Quick Start

This guide starts CronLite locally with Docker Compose, creates an API key, and schedules a test webhook.

## Prerequisites

- Docker and Docker Compose
- Go 1.24+ if building locally
- `curl`

## Start CronLite

From the CronLite repository:

```bash
./scripts/cronlite-up.sh
```

The script starts PostgreSQL and CronLite, waits for the health check, creates a local API key, and writes connection variables to `.cronlite.local.env`.

Load the generated local environment:

```bash
source .cronlite.local.env
```

Expected variables:

```bash
CRONLITE_URL=http://localhost:8080
CRONLITE_API_KEY=ec_...
```

## Create a Job

`timezone` is required when creating a job.

```bash
curl -X POST "${CRONLITE_URL}/jobs" \
  -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "test-job",
    "cron_expression": "* * * * *",
    "timezone": "UTC",
    "webhook_url": "https://httpbin.org/post",
    "webhook_secret": "my-secret"
  }'
```

## List Jobs

```bash
curl -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  "${CRONLITE_URL}/jobs"
```

## Check Health

```bash
curl "${CRONLITE_URL}/health"
curl "${CRONLITE_URL}/health?verbose=true"
```

## Stop Local Services

Keep local PostgreSQL data:

```bash
./scripts/cronlite-down.sh
```

Remove local PostgreSQL data too:

```bash
./scripts/cronlite-down.sh --volumes
```

## Manual Docker Bootstrap

```bash
docker compose up -d --build
docker compose exec cronlite cronlite create-key default local-dev
export CRONLITE_URL="http://localhost:8080"
export CRONLITE_API_KEY="ec_..."
```

## Build From Source

```bash
go build -o cronlite ./cmd/easycron
createdb cronlite
for f in schema/0*.sql; do psql cronlite < "$f"; done
export DATABASE_URL="postgres://localhost/cronlite?sslmode=disable"
./cronlite create-key default local-dev
./cronlite serve
```
