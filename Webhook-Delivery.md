# Webhook Delivery

Each due job creates an execution. CronLite then sends an HTTP `POST` to the configured `webhook_url`.

## Request Headers

CronLite includes stable identifiers for deduplication and signature verification:

```http
X-CronLite-Event-ID: <attempt-uuid>
X-CronLite-Execution-ID: <execution-uuid>
X-CronLite-Signature: <hmac-sha256-hex>
```

Use `X-CronLite-Execution-ID` as the idempotency key in webhook receivers. Retries and re-emits preserve the execution identity.

## Signature Verification

If `webhook_secret` is configured, CronLite signs the request body with HMAC-SHA256.

Go example:

```go
func verifySignature(secret string, body []byte, signature string) bool {
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(body)
    expected := hex.EncodeToString(mac.Sum(nil))
    return hmac.Equal([]byte(expected), []byte(signature))
}
```

## Retry Policy

CronLite attempts delivery up to four times:

1. Immediate
2. 30 seconds
3. 2 minutes
4. 10 minutes

Retryable failures:

- Network errors
- Timeouts
- HTTP `429`
- HTTP `5xx`

Non-retryable failures:

- HTTP `4xx` except `429`

After all attempts are exhausted, the execution is marked `failed`.

## Circuit Breaker

CronLite has a per-URL in-memory circuit breaker. After the configured failure threshold, the circuit opens and matching executions are marked `failed` without making an HTTP call.

Key settings:

```bash
CIRCUIT_BREAKER_THRESHOLD=5
CIRCUIT_BREAKER_COOLDOWN=2m
```

Set `CIRCUIT_BREAKER_THRESHOLD=0` to disable the circuit breaker.

## Receiver Requirements

Webhook receivers should:

- Treat `X-CronLite-Execution-ID` as an idempotency key
- Verify `X-CronLite-Signature` when a secret is configured
- Return `2xx` only after durable processing
- Return `429` or `5xx` for retryable transient failures
- Avoid using private or link-local URLs; CronLite rejects them for SSRF protection
