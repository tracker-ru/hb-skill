---
name: heartbeat-monitoring
description: "Integrate AI agents and bots with Tracker.ru Heartbeat API. Use when building agents that need liveness monitoring, health checks, or scheduled task verification. Triggers on: heartbeat, health check, liveness, ping monitoring, cron monitoring, agent monitoring."
homepage: https://tracker.ru
---

# Heartbeat Monitoring for AI Agents

Send "I'm alive" pings from your AI agent to [Tracker.ru](https://tracker.ru) Heartbeat API. If a ping is missed — you get notified via Telegram or Email.

**Endpoint:** `https://hb.tracker.ru/ping/{token}`

## Quick Start

```bash
# Simplest ping — just GET the URL
curl -fsS --retry 3 https://hb.tracker.ru/ping/{token}
```

Replace `{token}` with your monitor's token from the Tracker.ru dashboard.

## Setup

1. Sign up at [tracker.ru](https://tracker.ru) (free plan includes 1 heartbeat monitor)
2. Go to **Dashboard → Heartbeat → Create Monitor**
3. Configure:
   - **Name** — descriptive name (e.g., "My AI Agent", "Nightly Report Bot")
   - **Period** — expected ping interval (1 min – 24 hours)
   - **Grace period** — extra time before alerting (tolerance for delays)
   - **Auth mode** — `Token only` (default) or `Token + Secret`
   - **Notifications** — Telegram and/or Email
4. Copy the **Ping URL** — you'll use it in your agent

## API Reference

### Ping Endpoint

```
GET/POST/HEAD https://hb.tracker.ru/ping/{token}
```

### Optional Message

Send diagnostic info with each ping (max 64 chars, truncated automatically):

| Method | Parameter | Example |
|--------|-----------|---------|
| `GET` | `msg` (query string) | `?msg=v2.4.1` |
| `POST` | `message` (form body) | `-d "message=task completed"` |

### Auth Modes

**Token only** (default) — no extra headers needed:

```bash
curl -fsS --retry 3 https://hb.tracker.ru/ping/{token}
```

**Token + Secret** — add `X-Heartbeat-Secret` header:

```bash
curl -fsS --retry 3 -H "X-Heartbeat-Secret: {secret}" https://hb.tracker.ru/ping/{token}
```

### Response Codes

| Code | Meaning |
|------|---------|
| `200 OK` | Ping accepted |
| `401 Unauthorized` | Wrong or missing secret (Token + Secret mode) |
| `404 Not Found` | Token not found or monitor inactive |
| `429 Too Many Requests` | Rate limit exceeded (30 req/min per token) |

## Integration Examples

### Python Agent

```python
import requests

HEARTBEAT_URL = "https://hb.tracker.ru/ping/{token}"

def run_agent():
    result = do_work()

    # Ping on success
    try:
        requests.get(HEARTBEAT_URL, params={"msg": "ok"}, timeout=10)
    except requests.RequestException:
        pass  # Don't crash the agent if ping fails

run_agent()
```

### Node.js Agent

```javascript
const HEARTBEAT_URL = "https://hb.tracker.ru/ping/{token}";

async function runAgent() {
  await doWork();

  // Ping on success
  try {
    await fetch(`${HEARTBEAT_URL}?msg=ok`);
  } catch {
    // Don't crash the agent if ping fails
  }
}

runAgent();
```

### Go Agent

```go
func main() {
    if err := runAgent(); err != nil {
        log.Fatal(err)
    }

    // Ping on success
    resp, err := http.Get("https://hb.tracker.ru/ping/{token}?msg=ok")
    if err != nil {
        log.Printf("heartbeat ping failed: %v", err)
    } else {
        resp.Body.Close()
    }
}
```

### Bash / Cron

```bash
#!/bin/bash
set -e

# Your task here
/usr/local/bin/my-task.sh

# Ping only if task succeeded (set -e stops on error)
curl -fsS --retry 3 "https://hb.tracker.ru/ping/{token}?msg=done"
```

Cron example:
```
*/5 * * * * /usr/local/bin/my-task.sh && curl -fsS --retry 3 "https://hb.tracker.ru/ping/{token}"
```

### With Secret (any language)

```python
requests.get(
    "https://hb.tracker.ru/ping/{token}",
    headers={"X-Heartbeat-Secret": "{secret}"},
    timeout=10,
)
```

```bash
curl -fsS --retry 3 -H "X-Heartbeat-Secret: {secret}" https://hb.tracker.ru/ping/{token}
```

## Best Practices

1. **Ping after success, not before** — use `&&` in shell, or ping inside `try` after the main logic
2. **Don't crash on ping failure** — wrap in try/catch, the ping is informational
3. **Use `--retry 3`** in curl — networks are unreliable
4. **Set a timeout** — 10 seconds is usually enough (`timeout=10` in Python, `--max-time 10` in curl)
5. **Match period to your schedule** — if cron runs every 5 min, set period to 5 min
6. **Use grace period wisely** — if your task takes 1–3 min, set grace to 3 min
7. **Send diagnostic messages** — version, status, or task result in `msg` param (max 64 chars)

## Pricing

| Plan | Monitors | Min Period |
|------|----------|------------|
| Free | 1 | 5 min |
| Basic | 5 | 1 min |
| Pro | 20 | 1 min |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `404 Not Found` | Check token is correct (32 chars), monitor is active |
| `401 Unauthorized` | Monitor uses Token + Secret mode — add `X-Heartbeat-Secret` header |
| `429 Too Many Requests` | You're pinging too fast (limit: 30/min). Reduce frequency |
| No notifications | Check Telegram bot is connected in Profile → Notifications |
