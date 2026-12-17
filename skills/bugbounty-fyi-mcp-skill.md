# Bugbounty.fyi MCP Skill

Operational workflow for using the free bugbounty.fyi MCP server to classify scope and prioritize targets before any active recon.

## 1 When to use

- Starting a new program or domain and you need current scope, reward tables, and safe-harbour language.
- Filtering live hosts against in-scope assets after passive recon.
- Looking up whether a discovered Android package, smart contract, or API host is covered by any public bounty.
- Cross-checking an AI-generated summary of a policy against the original text.

## 2 Prerequisites

- Client that supports Streamable HTTP MCP (Claude Code, Cursor, VS Code, Gemini CLI, Codex, etc.).
- Ability to add a remote MCP server without authentication.
- In-scope testing permission already obtained from the program; this skill is recon/prep only.

## 3 Workflow (numbered, commands)

1. Add the server:
   ```bash
   claude mcp add --transport http --scope user bugbounty https://mcp.bugbounty.fyi/
   ```
2. Verify:
   ```bash
   claude mcp list
   ```
   Confirm seven tools are listed.
3. In a new session ask:
   > Use bugbounty check_scope on api.target.com and www.target.com. Quote the matching scope lines and any exclusions.
4. For prioritization:
   > Use bugbounty search_programs kind=bounty asset_type=android min_reward_usd=25000 limit=10. List slug, platform, and top reward.
5. Record the program slug, as_of date, and any reward table differences in your notes before proceeding to active recon.

## 4 Quality gate (measurable)

- Every target you later test has a matching `check_scope` result logged with the exact policy quote.
- No active request is sent to a host that returned “out of scope” or “not listed”.
- Policy summary used in notes matches the original text returned by `get_policy` on at least the reward and safe-harbour sections.

## 5 Common pitfalls

- Treating the MCP answer as current permission; always open the official policy page linked in the result.
- Forgetting rate limits and looping tool calls.
- Using the server from an agent that has write or network tools enabled without human approval gates.
- Assuming “live” status means the program is currently accepting reports; cross-check the platform page.

## 6 Sources (raw URLs)

- https://bugbounty.fyi/mcp
- https://mcp.bugbounty.fyi/
