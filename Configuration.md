# Configuration

CronLite is configured with environment variables.

## Required

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |

## Common Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTP_ADDR` | `:8080` | Listen address |
| `API_KEY` | empty | Legacy static Bearer token fallback |
| `TICK_INTERVAL` | `30s` | Scheduler polling interval |
| `DISPATCH_MODE` | `channel` | `channel` or `db` |
| `DISPATCHER_WORKERS` | `1` | Concurrent dispatch workers |
| `DB_POLL_INTERVAL` | `500ms` | Idle poll interval for DB dispatch mode |
| `RECONCILE_ENABLED` | `false` | Enable orphan and stale execution recovery |
| `RECONCILE_INTERVAL` | `5m` | Reconciler scan frequency |
| `RECONCILE_THRESHOLD` | `15m` | Age before emitted executions are considered orphaned |
| `RECONCILE_REQUEUE_THRESHOLD` | `2m` | Age before stale in-progress executions are requeued |
| `RECONCILE_BATCH_SIZE` | `100` | Max recovery batch size |
| `METRICS_ENABLED` | `false` | Enable Prometheus metrics |
| `METRICS_PATH` | `/metrics` | Metrics route |
| `RATE_LIMIT` | `10` | Per-IP request rate limit |
| `NAMESPACE_RATE_LIMIT` | `100` | Per-namespace request rate limit |

## Database Pooling

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_OP_TIMEOUT` | `5s` | Max duration per DB operation |
| `DB_MAX_OPEN_CONNS` | `25` | Max open DB connections |
| `DB_MAX_IDLE_CONNS` | `5` | Max idle DB connections |
| `DB_CONN_MAX_LIFETIME` | `30m` | Max lifetime for a DB connection |
| `DB_CONN_MAX_IDLE_TIME` | `5m` | Max idle time for a DB connection |

## Shutdown

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTP_SHUTDOWN_TIMEOUT` | `10s` | Graceful HTTP shutdown timeout |
| `DISPATCHER_DRAIN_TIMEOUT` | `30s` | Dispatcher drain timeout |

## Leader Election

Used in DB dispatch mode.

| Variable | Default | Description |
|----------|---------|-------------|
| `LEADER_LOCK_KEY` | `728379` | PostgreSQL advisory lock key |
| `LEADER_RETRY_INTERVAL` | `5s` | Retry interval for acquiring leadership |
| `LEADER_HEARTBEAT_INTERVAL` | `2s` | Local leader DB connection health check |

All instances sharing one PostgreSQL database must use the same `LEADER_LOCK_KEY`.

## Delivery Safety

| Variable | Default | Description |
|----------|---------|-------------|
| `EVENTBUS_BUFFER_SIZE` | `100` | In-memory event bus capacity for channel mode |
| `MAX_FIRES_PER_TICK` | `1000` | Safety cap for executions emitted per job per tick |
| `CIRCUIT_BREAKER_THRESHOLD` | `5` | Consecutive failures before circuit opens |
| `CIRCUIT_BREAKER_COOLDOWN` | `2m` | Cooldown before retry probe |

## Production Baseline

```bash
DATABASE_URL=postgres://user:pass@host:5432/cronlite?sslmode=require
DISPATCH_MODE=db
RECONCILE_ENABLED=true
METRICS_ENABLED=true
DISPATCHER_WORKERS=2
```

For multi-instance deployments, keep `DATABASE_URL`, `DISPATCH_MODE`, and `LEADER_LOCK_KEY` identical across all instances.
