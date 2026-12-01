# Pauhu Linux Client

Pauhu command line for Linux.

**Reading this repository is free. Using the Pauhu demo backend needs a free Pauhu developer key.** Get a free Pauhu developer key by signing in with GitHub at https://api.pauhu.ai/v1/dev/github/start (terms: https://pauhu.dev/developer-terms/) (valid 90 days, 50 requests a day reset 00:00 UTC, at most 5 a minute). Requests go to the Pauhu demo backend; without a key it returns no result.

- AI assistants: read [AGENTS.md](AGENTS.md).
- MCP clients: [server.json](server.json) (remote, header `Authorization: Bearer <key>`).

Status: proposed. Licence: Apache-2.0.

Copyright © 2026 Pauhu Ltd. Written and maintained by Pauhu Ltd.

## Quickstart

1. Get a free Pauhu developer key by signing in with GitHub at https://api.pauhu.ai/v1/dev/github/start (terms: https://pauhu.dev/developer-terms/)
2. Set it in your own shell: `export PAUHU_DEV_KEY=...` (never commit it).
3. Run one of `bash examples/quickstart.sh`, `node examples/quickstart.mjs` or `python3 examples/quickstart.py`. Each lists the tools the backend offers you.
4. Connect your AI coding tool with [examples/mcp-config.json](examples/mcp-config.json) or [server.json](server.json).

Without a key the examples stop with a message and the backend returns no answers.

## What It Does

For developers and system administrators working on Linux. It provides access to the Pauhu knowledge engine from the command line. Users can ask about commands, build failures and system configuration. Direct terminal session and build execution are proposed.

## Backend Tools It Uses

- `ask`: Linux and system administration questions.
- `pauhu_code`: Shell commands and programming questions.
- `pauhu_search`: Search technical reference material.

## Example

How can I identify which process is listening on port 8080?

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "pauhu_code",
    "arguments": {
      "intent": "How can I identify which process is listening on port 8080?"
    }
  }
}
```

Arguments are illustrative; run quickstart to see each tool's schema.

## Limits

- Free developer key: 50 requests a day.
- Does not execute shell commands.
- Does not inspect or modify system configuration.
- No terminal execution tool is currently listed.
- Direct terminal and build control are proposed.

## The Pauhu Menu

This repository is one item on [the Pauhu Menu](https://github.com/pauhu), which lists every Pauhu repository and the developer key terms in one place.

## Build Your Own Expansion Pack

Fork this base pack and add your own tools; see [EXTENDING.md](EXTENDING.md). Keep the LICENSE and NOTICE files.
