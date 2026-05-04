# Troubleshooting

## Job Creation Fails

Check that the request includes all required fields:

- `name`
- `cron_expression`
- `timezone`
- `webhook_url`

`timezone` is required. Use an IANA timezone such as `UTC` or `America/Toronto`.

## API Returns 401

Verify:

- `Authorization: Bearer <token>` is present.
- The token starts with `ec_` if it was created by CronLite.
- The API key has not been revoked.
- The request is going to the intended CronLite instance.

The legacy `API_KEY` environment variable can also authenticate requests into the `default` namespace.

## Webhooks Are Not Delivered

Check:

- The job is enabled.
- The cron expression and timezone resolve to the expected next run.
- The webhook URL is public and not blocked by SSRF protection.
- The receiver is not returning `4xx` responses.
- The circuit breaker is not open.
- Dispatcher metrics and logs show attempts.

Useful API calls:

```bash
curl -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  "${CRONLITE_URL}/jobs/{id}/next-run"

curl -H "Authorization: Bearer ${CRONLITE_API_KEY}" \
  "${CRONLITE_URL}/jobs/{id}/executions"
```

## Executions Are Stuck as `emitted`

Stuck `emitted` executions are usually orphaned. Enable the reconciler:

```bash
RECONCILE_ENABLED=true
```

Detection query:

```sql
SELECT id, job_id, scheduled_at, created_at
FROM executions
WHERE status = 'emitted'
  AND created_at < NOW() - INTERVAL '10 minutes';
```

## Multiple Instances Deliver Duplicate Work

Do not run more than one instance with channel dispatch mode:

```bash
DISPATCH_MODE=channel
```

For multiple instances, use:

```bash
DISPATCH_MODE=db
LEADER_LOCK_KEY=728379
RECONCILE_ENABLED=true
```

## Failover Is Slow

Leader failover depends on PostgreSQL releasing a dead connection. Tune PostgreSQL TCP keepalives:

```conf
tcp_keepalives_idle = 10
tcp_keepalives_interval = 5
tcp_keepalives_count = 3
```

Also verify all instances use the same `LEADER_LOCK_KEY`.

## Circuit Breaker Is Skipping Webhooks

The circuit breaker opens after repeated failures for a URL. While open, CronLite marks matching executions as `failed` without making HTTP calls.

Check receiver health, then either wait for cooldown or lower-risk test with a known-good webhook URL.

Relevant settings:

```bash
CIRCUIT_BREAKER_THRESHOLD=5
CIRCUIT_BREAKER_COOLDOWN=2m
```

## Local Stack Will Not Start

Try:

```bash
docker compose ps
docker compose logs cronlite
docker compose logs postgres
```

Then validate configuration:

```bash
go build -o cronlite ./cmd/easycron
./cronlite validate
./cronlite config
```

`cronlite config` masks secrets and is safe to use for diagnostics.
