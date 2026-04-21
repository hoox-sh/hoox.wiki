# Agent Worker - AI & Risk Management

> Proactive intelligence layer for portfolio monitoring and risk management

## Overview

The `agent-worker` runs continuously on a cron schedule to monitor portfolio health, enforce risk limits, and optimize position exits. It integrates with the AI Gateway for multi-provider inference.

## Features

- **Cron-Driven Observation**: Runs every 5 minutes to fetch live market data
- **Global Kill Switch**: Automatically halts trading on max drawdown breach
- **Dynamic Trailing Stops**: Manages position exits based on price movement
- **Multi-Provider AI**: Supports Workers AI, OpenAI, Anthropic, Google AI

## Configuration

All settings are stored in KV under the `agent:config` key:

```json
{
  "defaultProvider": "workers-ai",
  "fallbackChain": ["workers-ai", "openai"],
  "modelMap": {
    "workers-ai": "@cf/meta/llama-3.1-8b-instruct",
    "openai": "gpt-4o-mini"
  },
  "timeoutMs": 30000,
  "retryCount": 3
}
```

## Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/agent/config` | GET | Get current configuration |
| `/agent/config` | POST | Update configuration |
| `/agent/models` | GET | List available models |
| `/agent/test-model` | POST | Test a specific model |
| `/agent/health` | GET | Provider health status |
| `/agent/chat` | POST | Send chat message |
| `/agent/embedding` | POST | Generate embeddings |

## Supported Models

### Cloudflare Workers AI
- `@cf/meta/llama-3.1-8b-instruct` - Chat
- `@cf/meta/llama-3.2-11b-vision-instruct` - Vision
- `@cf/deepseek-ai/deepseek-r1-distill-qwen-32b` - Reasoning
- `@cf/qwen/qwen2.5-coder-32b-instruct` - Code
- `@cf/baai/bge-base-en-v1.5` - Embeddings

### External Providers
- OpenAI: GPT-4o, GPT-4o-mini
- Anthropic: Claude 3 Haiku, Sonnet
- Google: Gemini 1.5 Flash, Pro

## Development

```bash
cd workers/agent-worker
bun install
bun test
bunx wrangler dev
```

## Testing

```bash
bun test        # Run tests
bun test:watch # Watch mode
```