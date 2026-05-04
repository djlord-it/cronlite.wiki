# Architecture

CronLite is organized as a layered Go service. The domain layer defines pure models and repository interfaces, services implement business rules, PostgreSQL stores persistent state, and transport layers expose REST and MCP interfaces.

## Major Components

| Component | Responsibility |
|-----------|----------------|
| REST API | Accepts job, execution, schedule, and API key requests |
| MCP Server | Exposes agent-friendly tools backed by the same service layer |
| Scheduler | Finds due jobs and creates execution records |
| Dispatcher | Claims executions and delivers webhooks |
| Reconciler | Recovers orphaned or stale executions |
| Leader Election | Uses PostgreSQL advisory locks so only one instance schedules |
| PostgreSQL Store | Persists jobs, schedules, executions, attempts, API keys, and tags |
| Metrics | Emits Prometheus metrics when enabled |

## Repository Layout

| Path | Purpose |
|------|---------|
| `cmd/easycron` | CLI entrypoint for the CronLite server |
| `cmd/easycron-mcp` | Standalone MCP stdio proxy |
| `internal/domain` | Models and repository interfaces |
| `internal/service` | Business logic |
| `internal/store/postgres` | SQL repository implementations |
| `internal/api` | REST handlers, OpenAPI-generated types, middleware |
| `internal/mcp` | MCP tool definitions and handlers |
| `internal/scheduler` | Due-job detection and execution creation |
| `internal/dispatcher` | Webhook delivery and retries |
| `internal/reconciler` | Recovery for orphaned/stale executions |
| `internal/leaderelection` | PostgreSQL advisory lock leader election |
| `schema` | Ordered SQL migrations |

## Execution Flow

```mermaid
flowchart LR
    Client[Client or Agent] --> API[REST API / MCP]
    API --> DB[(PostgreSQL)]
    DB --> Scheduler[Scheduler]
    Scheduler --> Execution[Execution Row]
    Execution --> Dispatcher[Dispatcher Workers]
    Dispatcher --> Webhook[Webhook Target]
    Reconciler[Reconciler] --> Execution
```

1. A client creates a job with a cron expression, timezone, and webhook URL.
2. The API stores the job and schedule in PostgreSQL under the caller namespace.
3. The scheduler creates an execution when the job is due.
4. Dispatch workers claim executions and POST to the configured webhook URL.
5. Delivery attempts are recorded.
6. The reconciler re-emits or requeues work that became stuck after crashes or stale claims.

## Dispatch Modes

| Mode | Best for | Behavior |
|------|----------|----------|
| `channel` | Single-instance development or simple deployments | In-memory event bus, no cross-instance coordination |
| `db` | Production and multi-instance deployments | PostgreSQL polling with `SKIP LOCKED`, crash-resilient rows |

Use `DISPATCH_MODE=db` for any horizontally scaled deployment.

## High Availability Model

In DB mode, every instance serves API traffic and runs dispatcher workers. Only the leader runs the scheduler and reconciler.

Leader election uses a PostgreSQL advisory lock. If the leader exits or loses its database connection, another instance can acquire the lock and continue scheduling.

The `(job_id, scheduled_at)` uniqueness constraint prevents duplicate execution creation during restarts or brief leadership transitions.
