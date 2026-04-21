# Development Guide

> Guide for developing and testing Hoox workers

## Quick Reference

### Commands

```bash
# Install dependencies
bun install

# Run tests
bun test

# Run tests in watch mode
bun test:watch

# Local development
bunx wrangler dev

# Deploy to Cloudflare
bunx wrangler deploy

# Generate types
bunx wrangler types

# View logs
bunx wrangler tail
```

### Per Worker

Each worker follows the same patterns:

```bash
cd workers/<worker-name>
bun install
bun test
bunx wrangler dev
```

## Test Coverage

| Worker | Tests | Status |
|---|---|---|
| agent-worker | 13 | ✓ Passing |
| dashboard-worker | 11 | ✓ Passing |
| d1-worker | 6 | ✓ Passing |
| trade-worker | 13 | ✓ Passing |
| hoox | - | - |
| telegram-worker | - | - |

## Testing Patterns

### Mocking Bindings

```typescript
import { describe, expect, test, beforeEach } from "bun:test";

describe("Worker", () => {
  const mockEnv = {
    KV: { get: () => null, put: () => Promise.resolve() },
    SERVICE: { fetch: () => Promise.resolve(new Response("OK")) }
  };

  test("should process request", async () => {
    // Test logic
  });
});
```

### Service Bindings

Mock internal service calls:

```typescript
TRADE_SERVICE: {
  fetch: async (url, options) => {
    return new Response(JSON.stringify({ success: true }), { status: 200 });
  }
}
```

### KV Bindings

Mock KV namespace:

```typescript
CONFIG_KV: {
  get: vi.fn().mockResolvedValue(null),
  put: vi.fn().mockResolvedValue(undefined)
}
```

## Local Development

Start local dev server:

```bash
bunx wrangler dev --port 8787
```

With all workers, use the management script:


```bash
bun run scripts/manage.ts workers dev hoox
```

## Wrangler Configuration

Workers use either `wrangler.toml` or `wrangler.jsonc`:

- Use `bunx wrangler` rather than global `wrangler`
- TypeScript is handled automatically by Bun

## Next Steps

- [Testing](testing.md)
- [Debugging](debugging.md)
- [Local Development](local-dev.md)