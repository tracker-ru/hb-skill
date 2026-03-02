# hb-skill — Heartbeat Monitoring Skill for AI Agents

An [OpenClaw](https://openclaw.ai) / [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for integrating AI agents and bots with [Tracker.ru](https://tracker.ru) Heartbeat API.

Your agent sends periodic "I'm alive" pings. If a ping is missed — you get notified via Telegram or Email.

## Installation

### OpenClaw (recommended)

Install from [ClawHub](https://clawhub.ai):

```bash
clawhub install tracker-ru/heartbeat-monitoring
```

Or install manually — clone and copy to your OpenClaw skills directory:

```bash
git clone https://github.com/tracker-ru/hb-skill.git
cp -r hb-skill ~/.openclaw/skills/heartbeat-monitoring
```

After installing, the skill is available as `/heartbeat-monitoring` in OpenClaw.

Verify it's loaded:

```bash
openclaw skills list --eligible
```

### Claude Code

Add to your project's `.claude/settings.json`:

```json
{
  "skills": [
    "github:tracker-ru/hb-skill"
  ]
}
```

Or install globally in `~/.claude/settings.json` to use across all projects.

### Manual (any agent)

The skill is a single `SKILL.md` file. Copy it into your agent's skills directory:

```bash
# OpenClaw
mkdir -p ~/.openclaw/skills/heartbeat-monitoring
curl -o ~/.openclaw/skills/heartbeat-monitoring/SKILL.md \
  https://raw.githubusercontent.com/tracker-ru/hb-skill/main/SKILL.md

# Claude Code
mkdir -p .claude/skills/heartbeat-monitoring
curl -o .claude/skills/heartbeat-monitoring/SKILL.md \
  https://raw.githubusercontent.com/tracker-ru/hb-skill/main/SKILL.md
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

`SKILL.md` contains everything the agent needs:

- **Quick Start** — one-liner ping command
- **Setup** — how to create a monitor and get a token
- **API Reference** — endpoint, HTTP methods, auth modes, response codes, optional message parameter
- **Integration Examples** — Python, Node.js, Go, Bash/cron, with and without secret
- **Best Practices** — retry, timeout, error handling, period matching
- **Troubleshooting** — common errors and fixes

## Usage Examples

### Python

```python
import requests

def run_agent():
    result = do_work()
    try:
        requests.get("https://hb.tracker.ru/ping/{token}", params={"msg": "ok"}, timeout=10)
    except requests.RequestException:
        pass  # Don't crash the agent if ping fails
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

## Compatibility

This skill follows the [AgentSkills](https://agent-skills.md) spec and works with:

- **[OpenClaw](https://openclaw.ai)** — via ClawHub or manual install to `~/.openclaw/skills/`
- **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** — via `settings.json` or manual copy to `.claude/skills/`
- **Any agent** supporting SKILL.md format

## Links

- [Tracker.ru](https://tracker.ru) — monitoring service
- [Heartbeat documentation](https://tracker.ru/docs/heartbeat-monitoring) — full docs
- [ClawHub](https://clawhub.ai) — OpenClaw skill registry

## License

MIT
