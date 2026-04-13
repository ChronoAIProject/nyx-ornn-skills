# nyx-ornn-skills

Ornn-compatible AI skills for NyxID proxy integration.

## Skills

### nyx-proxy

General-purpose NyxID proxy skill. Teaches agents to discover services, make proxy
requests, and handle errors through the `nyxid` CLI.

### nyx-lark

Lark/Feishu integration via NyxID proxy. Replaces lark-cli entirely — agents call
Lark OpenAPI directly through `nyxid proxy request` with automatic credential injection.

## Prerequisites

- `nyxid` CLI v0.2.0+ installed and logged in
- At least one service registered (`nyxid service list`)
- For nyx-lark: `api-lark-bot` and/or `api-lark` services configured

## Local Install (Claude Code)

```bash
cp -r nyx-proxy ~/.claude/skills/nyx-proxy
cp -r nyx-lark ~/.claude/skills/nyx-lark
```

## Publish to Ornn

Upload via the Ornn web UI at https://ornn.chrono-ai.fun or use the ornn-upload skill.
