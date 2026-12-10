# Agentic Threat Awareness Skill

## 1. When to use

Use this skill at the start of any engagement on a program that lists AI features, chatbots, agents, or MCP integrations, or when recon surfaces hostnames containing agent/mcp/copilot. It operationalizes the 2026 agentic threat landscape (ARTEX, autonomous recon) into a short discovery and prioritization workflow before deeper testing.

## 2. Prerequisites

- Scoped program with explicit permission for passive recon and limited active probing.
- Standard recon output (httpx.txt, resolved hosts).
- Access to certificate transparency (crt.sh or similar) and GitHub search (public).
- Familiarity with [[AI-Agent-Exposure-Playbook]] and [[MCP-Security]].

## 3. Workflow (numbered, commands)

1. Filter existing recon for agent signals:
   ```bash
   grep -iE 'agent|copilot|mcp|assistant|ai-' httpx.txt > agent_candidates.txt
   ```
2. Query certificate transparency for additional candidates:
   ```bash
   curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | grep -iE 'agent|mcp|ai-' | sort -u >> agent_candidates.txt
   ```
3. For each candidate host, fetch the homepage and search for iframe embeds:
   ```bash
   curl -sL "https://candidate.example.com" | grep -i iframe
   ```
4. Check for MCP-related paths or OAuth metadata (respect rate limits):
   ```bash
   curl -sI "https://candidate.example.com/.well-known/oauth-authorization-server" 
   curl -s "https://candidate.example.com/mcp" | head -20
   ```
5. Review GitHub organization for public MCP or agent repositories (manual or via API if token available).
6. Prioritize candidates that respond unauthenticated and expose tools or data. Document evidence and move to targeted validation only if in scope.

## 4. Quality gate (measurable)

- At least one concrete artifact produced (agent_candidates.txt or iframe evidence snippet).
- Every candidate host cross-checked against the program’s official scope list before any active request beyond HEAD/GET of public pages.
- Zero out-of-scope hosts probed.
- Findings logged with timestamp, URL, and observed capability (or “no capability observed”).

## 5. Common pitfalls

- Aggressive scanning of agent endpoints that triggers rate limits or program bans.
- Reporting “exposed agent” without demonstrating an unauthenticated capability or data leak.
- Confusing marketing “AI-powered” pages with actual agent/MCP infrastructure.
- Ignoring platform rules on AI-assisted testing (see [[Platform-Rules-2026]]).

## 6. Sources

- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/
- https://enclave.ai/learn/artex
- https://wiki/AI-Agent-Exposure-Playbook.md (internal)
- https://wiki/Agentic-Threat-Landscape-2026.md (internal)
