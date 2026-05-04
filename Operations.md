# Operations

This page covers production deployment, high availability, monitoring, and operational safety.

## Production Checklist

- Apply all SQL migrations in `schema/` in order.
- Use `DISPATCH_MODE=db` in production.
- Set `RECONCILE_ENABLED=true`.
- Set `METRICS_ENABLED=true`.
- Create at least one API key before exposing traffic.
- Configure webhook receivers to be idempotent with `X-CronLite-Execution-ID`.
- Use `sslmode=require` or stricter in `DATABASE_URL`.
- Monitor `/health?verbose=true` and Prometheus metrics.
- Alert on orphaned executions, no leader, split brain, and circuit-breaker activity.

## Applying Migrations

CronLite uses ordered SQL files:

```bash
for f in schema/0*.sql; do psql "$DATABASE_URL" < "$f"; done
```

Current releases require the later migrations that add DB dispatch claiming, API keys, namespaces, tags, and execution acknowledgement support.

## Single Instance

For local development or a simple private deployment:

```bash
DISPATCH_MODE=channel
DATABASE_URL=postgres://...
```

Channel mode is simpler but uses an in-memory event bus. It is not safe for multiple instances.

## Multi-Instance High Availability

Use DB mode for horizontally scaled deployments:

```bash
DISPATCH_MODE=db
DATABASE_URL=postgres://user:pass@host:5432/cronlite?sslmode=require
LEADER_LOCK_KEY=728379
RECONCILE_ENABLED=true
METRICS_ENABLED=true
DISPATCHER_WORKERS=4
```

One instance holds the PostgreSQL advisory lock and runs scheduler plus reconciler. All instances serve the API and dispatch webhooks.

## Failover Timing

Leader failover depends on PostgreSQL detecting the dead leader connection and releasing the advisory lock.

Recommended PostgreSQL TCP keepalive settings:

```conf
tcp_keepalives_idle = 10
tcp_keepalives_interval = 5
tcp_keepalives_count = 3
```

Without tuned TCP keepalives, failover can take much longer than expected.

## Health Checks

```bash
curl http://localhost:8080/health
curl http://localhost:8080/health?verbose=true
```

Use verbose health checks for load balancers and deployment diagnostics.

## Metrics

Enable metrics:

```bash
METRICS_ENABLED=true
```

Important signals:

| Metric | Watch for |
|--------|-----------|
| `cronlite_orphaned_executions` | Any value greater than zero |
| `cronlite_eventbus_buffer_saturation` | Values above `0.8` |
| `cronlite_execution_latency_seconds` | High p95 or p99 |
| `cronlite_scheduler_tick_errors_total` | Any increase |
| `cronlite_dispatcher_delivery_outcomes_total` | Sustained failures or circuit-open outcomes |
| `cronlite_leader_is_leader` | `sum() == 0` or `sum() > 1` in HA mode |

Metric names may vary if older binaries still use the previous EasyCron prefix. Verify names from `/metrics` in your deployed version.

## Graceful Shutdown

On SIGINT or SIGTERM, CronLite stops in this order:

1. Scheduler
2. Reconciler
3. Dispatcher drain
4. HTTP server shutdown

Default maximum shutdown time is approximately:

```text
DISPATCHER_DRAIN_TIMEOUT + HTTP_SHUTDOWN_TIMEOUT = 30s + 10s
```

Configure orchestrators with a termination grace period of at least 45 seconds.

## HA Test

Run the integration test harness when Docker is available:

```bash
./scripts/ha_test.sh
```

The harness starts multiple instances, verifies a single leader, kills the leader, checks failover, and validates no duplicate scheduling.
