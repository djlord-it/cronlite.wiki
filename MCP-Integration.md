# MCP Integration

CronLite exposes MCP tools so AI agents can manage scheduled jobs without hand-writing REST calls.

## Embedded MCP Server

Every CronLite instance serves MCP over streamable HTTP at:

```text
/mcp
```

Use the same Bearer API key authentication model as REST. The API key namespace scopes all MCP operations.

## Standalone Stdio Proxy

For MCP clients that require stdio transport:

```bash
CRONLITE_URL=http://localhost:8080 \
CRONLITE_API_KEY=$CRONLITE_API_KEY \
go run ./cmd/easycron-mcp
```

Claude Desktop-style configuration:

```json
{
  "mcpServers": {
    "cronlite": {
      "command": "/path/to/easycron-mcp",
      "env": {
        "CRONLITE_URL": "http://localhost:8080",
        "CRONLITE_API_KEY": "ec_..."
      }
    }
  }
}
```

## Tools

| Tool | Description |
|------|-------------|
| `create-job` | Create a scheduled webhook job |
| `list-jobs` | List jobs in the current namespace |
| `get-job` | Get job details and recent executions |
| `update-job` | Partially update a job |
| `delete-job` | Permanently delete a job and its data |
| `pause-job` | Pause scheduled execution |
| `resume-job` | Resume a paused job |
| `trigger-job` | Trigger an immediate manual execution |
| `next-run` | Preview upcoming run times |
| `resolve-schedule` | Convert natural language or cron text into a validated cron expression |

## Recommended Agent Flow

1. Use `resolve-schedule` when the user provides natural language.
2. Use `create-job` with `name`, `cron_expression`, `timezone`, and `webhook_url`.
3. Use `next-run` to verify the schedule.
4. Use `list-jobs` or `get-job` before updates and deletes.
5. Treat `delete-job` as destructive and confirm intent before calling it.

## Operational Notes

- MCP operations are namespace-scoped by API key.
- Reverse proxies must support long-lived streaming connections for embedded MCP.
- The stdio proxy talks to the REST API and needs `CRONLITE_URL` plus `CRONLITE_API_KEY`.
