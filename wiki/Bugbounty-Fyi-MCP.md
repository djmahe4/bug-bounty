---
title: Bugbounty.fyi MCP
category: tooling
tags:
- mcp
- bugbounty
- recon
- programs
- scope
order: 62
---

# Bugbounty.fyi MCP

Purpose: Free, read-only Model Context Protocol server that lets an AI assistant look up live bug-bounty and VDP data—what a program pays, what is in scope, policy text, and recent changes—without signup or API key. Useful during Phase 0 scope classification and before any agentic recon.

## Connect

Server address (Streamable HTTP, no auth):

```
https://mcp.bugbounty.fyi/
```

Example Claude Code:

```bash
claude mcp add --transport http --scope user bugbounty https://mcp.bugbounty.fyi/
```

Example Cursor `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "bugbounty": {
      "url": "https://mcp.bugbounty.fyi/"
    }
  }
}
```

Other clients (VS Code, Gemini CLI, Codex) accept the same URL with Streamable HTTP transport. Confirm with `claude mcp list` or the client’s MCP status; seven tools should appear, starting with `search_programs`.

## Tools (all read-only)

- `search_programs` — filter by kind (bounty/vdp), platform, min reward, asset type (url, android, contract, …), safe harbour, status.
- `check_scope` — given host or URL, return matching program scopes and exclusions.
- `get_program` / `get_policy` — full program record and original policy text (when held).
- `get_changes` / `get_stats` — recent reward or scope changes and coverage stats.

Example prompt after connection:

> Use bugbounty to check whether api.example.com is in scope of any program. Quote the exact scope entry and list exclusions.

## Workflow

1. Connect the MCP once in your client.
2. Before starting recon on a new domain, call `check_scope` with the root domain and any discovered subdomains.
3. Use `search_programs` with `asset_type=android` or `min_reward_usd=50000` to prioritize high-value targets.
4. Pull `get_policy` and compare the AI summary against the original text for reward tables and safe-harbour language.
5. Log the program slug and as_of date in your notes so later reports cite the exact policy version.

## Pitfalls

- Policies change; always re-check before testing. The server’s as_of date is the last crawl, not a guarantee of real-time accuracy.
- Some programs hold only a summary; prefer the original policy text when available.
- Rate limits exist (roughly 120 req/min for MCP). Do not hammer it from automated loops.
- This is recon aid only—never treat an MCP answer as permission to test. Confirm against the program’s official policy page.

## Sources

- https://bugbounty.fyi/mcp
- https://mcp.bugbounty.fyi/ (live endpoint)

Related: [[AI-Agentic-Workflows|agentic workflows]], [[Recon-Methodology|recon methodology]], [[Tooling-2026|tooling]], [[Platform-Rules-2026|platform rules]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[home\|Home]]
- [[recon-methodology\|Recon Methodology]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
