# hb-skill — Heartbeat Monitoring Skill for AI Agents

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) for integrating AI agents and bots with [Tracker.ru](https://tracker.ru) Heartbeat API.

Your agent sends periodic "I'm alive" pings. If a ping is missed — you get notified via Telegram or Email.

## Installation

### Claude Code (recommended)

Add to your project's `.claude/settings.json`:

```json
{
  "skills": [
    "github:tracker-ru/hb-skill"
  ]
}
```

Or install globally in `~/.claude/settings.json` to use across all projects.

After adding, the skill is available as `/heartbeat-monitoring` in Claude Code.

### Manual

Clone the repo and symlink:

```bash
git clone https://github.com/tracker-ru/hb-skill.git
ln -s /path/to/hb-skill ~/.claude/skills/heartbeat-monitoring
```

### Copy SKILL.md

If you don't want to install as a skill, just copy `SKILL.md` into your project's `.claude/skills/heartbeat-monitoring/` directory:

```bash
mkdir -p .claude/skills/heartbeat-monitoring
curl -o .claude/skills/heartbeat-monitoring/SKILL.md \
  https://raw.githubusercontent.com/tracker-ru/hb-skill/master/SKILL.md
```

## Quick Start

1. Sign up at [tracker.ru](https://tracker.ru) (free plan = 1 heartbeat monitor)
2. Create a heartbeat monitor in **Dashboard → Heartbeat**
3. Copy the ping token
4. Add a ping to your agent:

```bash
curl -fsS --retry 3 https://hb.tracker.ru/ping/{token}
```

That's it. If the ping stops coming — you get a Telegram/Email alert.

## What's Inside

`SKILL.md` contains:

- API reference (endpoint, methods, auth modes, response codes)
- Integration examples (Python, Node.js, Go, Bash/cron)
- Best practices (retry, timeout, error handling)
- Pricing and troubleshooting

## Usage Examples

### Python

```python
import requests

def run_agent():
    result = do_work()
    requests.get("https://hb.tracker.ru/ping/{token}", params={"msg": "ok"}, timeout=10)
```

### Bash / Cron

```bash
*/5 * * * * /usr/local/bin/my-task.sh && curl -fsS --retry 3 "https://hb.tracker.ru/ping/{token}"
```

### With Secret Header

```bash
curl -fsS --retry 3 -H "X-Heartbeat-Secret: {secret}" https://hb.tracker.ru/ping/{token}
```

See `SKILL.md` for complete documentation with all examples.

## API Summary

| | |
|---|---|
| **Endpoint** | `https://hb.tracker.ru/ping/{token}` |
| **Methods** | `GET`, `POST`, `HEAD` |
| **Auth** | Token only (default) or Token + Secret (`X-Heartbeat-Secret` header) |
| **Message** | Optional, max 64 chars: `?msg=...` (GET) or `message=...` (POST body) |
| **Rate limit** | 30 requests/min per token |
| **Response** | `200` OK, `401` bad secret, `404` not found, `429` rate limited |

## Pricing

| Plan | Monitors | Min Period | Price |
|------|----------|------------|-------|
| Free | 1 | 5 min | Free |
| Basic | 5 | 1 min | — |
| Pro | 20 | 1 min | — |

## Links

- [Tracker.ru](https://tracker.ru) — monitoring service
- [Heartbeat documentation](https://tracker.ru/docs/heartbeat-monitoring) — full docs
- [Issue #148](https://github.com/tracker-ru/web/issues/148) — original task

## License

MIT
