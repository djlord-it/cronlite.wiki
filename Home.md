# CronLite Wiki

CronLite is a self-hosted cron-as-a-service for scheduling HTTP webhooks. It stores jobs in PostgreSQL, emits executions from cron expressions, delivers signed webhook callbacks with retries, and exposes both a REST API and MCP tools for agent-driven workflows.

## What CronLite Provides

- Namespace-scoped API keys for isolated tenants or projects
- Cron-based HTTP webhook scheduling
- HMAC-signed webhook payloads
- Automatic retries with bounded backoff
- Prometheus metrics and health checks
- Optional multi-instance high availability with PostgreSQL leader election
- MCP tools for AI agents to create, inspect, pause, resume, and trigger jobs

## Start Here

| Page | Use it for |
|------|------------|
| [Quick Start](Quick-Start) | Run CronLite locally and create your first job |
| [Architecture](Architecture) | Understand scheduler, dispatcher, leader election, and storage flow |
| [API Guide](API-Guide) | Work with REST endpoints and request examples |
| [Webhook Delivery](Webhook-Delivery) | Verify signatures, handle retries, and build idempotent receivers |
| [Configuration](Configuration) | Set environment variables for development and production |
| [Operations](Operations) | Deploy safely, scale horizontally, and monitor production |
| [MCP Integration](MCP-Integration) | Connect AI agents to CronLite |
| [Troubleshooting](Troubleshooting) | Diagnose common failures |

## Core Flow

1. A client creates a job through the REST API or MCP.
2. CronLite stores the job, schedule, delivery target, tags, and namespace in PostgreSQL.
3. The scheduler creates an execution when the cron schedule is due.
4. Dispatcher workers deliver the webhook with CronLite headers and an optional HMAC signature.
5. Failures are retried. Terminal executions end as `delivered` or `failed`.
6. In DB dispatch mode, the reconciler can recover orphaned or stale executions.

## Important Production Defaults

CronLite can run in simple single-instance mode, but production deployments should use DB dispatch mode:

```bash
DISPATCH_MODE=db
RECONCILE_ENABLED=true
METRICS_ENABLED=true
```

Do not run multiple instances with `DISPATCH_MODE=channel`. Channel mode uses an in-memory event bus and is intended for single-instance development or simple deployments only.
