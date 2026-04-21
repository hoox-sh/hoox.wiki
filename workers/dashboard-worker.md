# Dashboard Worker - UI & Settings

> Visual command center for the Hoox trading ecosystem

## Overview

The `dashboard-worker` provides a web-based UI for monitoring portfolios and configuring the system. It uses schema-driven configuration for extensible settings management.

## Pages

- **Overview**: Real-time portfolio metrics and AI health summaries
- **Positions**: Active positions with close actions
- **Logs**: System event log viewer
- **Settings**: Schema-driven configuration form

## Configuration Schema

Settings are defined in `config.schema.json` with extensible sections:

| Section | Description |
|---|---|
| Global | Kill switch, maintenance mode |
| Security | IP allowlist, API keys |
| Risk | Position limits, drawdown |
| Agent | AI provider, timeout |
| Notifications | Telegram, email alerts |

## Extending Configuration

Add new settings to `config.schema.json`:

```json
{
  "sections": [{
    "id": "custom",
    "title": "Custom Settings",
    "fields": [{
      "key": "custom:my_setting",
      "label": "My Setting",
      "type": "text",
      "category": "custom"
    }]
  }]
}
```

Types supported: `text`, `number`, `boolean`, `json`, `select`, `textarea`

## Development

```bash
cd workers/dashboard-worker
bun install
bun test
bunx wrangler dev
```

## Testing

```bash
bun test        # Run tests
bun test:watch # Watch mode
```