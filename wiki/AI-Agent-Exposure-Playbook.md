---
title: AI Agent Exposure Playbook
category: recon
tags:
- ai
- agent
- mcp
- exposure
- recon
order: 22
---

# AI Agent Exposure Playbook

Purpose: Discover and assess publicly exposed AI agents and MCP servers that appear in 2025–2026 attack-surface measurements. Treat every candidate as out-of-scope until the program explicitly lists it. Prefer passive methods first.

## Workflow

### Passive discovery

1. Search for iframe embeds of agent UIs using public backlink or reverse-link tools (the same class marketers use). Look for known agent frameworks or MCP inspector paths.
2. Certificate transparency and subdomain patterns that include `agent`, `copilot`, `mcp`, or `assistant`.
3. Shodan / Censys queries for known MCP or agent banners (respect rate limits and program rules).

```bash
# Example passive subdomain filter (after subfinder/httpx)
grep -E 'agent|copilot|mcp|assistant|ai-' httpx.txt | tee agent_candidates.txt

# Certificate transparency for agent-related names
curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | grep -iE 'agent|mcp|copilot' | sort -u
```

### Capability mapping (authorized only)

Once an in-scope agent is confirmed:

- List tools it exposes (MCP `tools/list` or UI equivalent).
- Note identities, scopes, and whether unauthenticated access is possible.
- Test only with accounts you control; never invoke destructive tools.

Why it works: many agents are embedded without the operator realizing they are reachable from the internet; iframe and backlink trails surface them before active scanning. When to use: after standard subdomain enumeration when the program includes AI features or when public research shows exposed agents for the organization.

## Pitfalls

- Unauthenticated MCP servers can proxy access to internal tools; connecting one without authorization is out of scope.
- Tool descriptions may contain hidden instructions (tool poisoning). Review before any interaction.
- Microsoft Threat Intelligence (November 2026) observed agentic frameworks used to scan public GitHub for secrets; do not replicate that behavior outside authorized testing.

## Sources

- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/
- https://owasp.org/www-project-mcp-top-10/

Related: [[AI-Agentic-Workflows|agentic workflows]], [[MCP-Security|MCP security]], [[Recon-Methodology|recon pipeline]], [[Cloud-IAM-Playbook|cloud playbook]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[cloud-iam-playbook\|Cloud IAM Playbook]]
- [[home\|Home]]
- [[mcp-security\|MCP Security]]
- [[recon-methodology\|Recon Methodology]]
- [[web3-smart-contract-playbook\|Web3 Smart Contract Playbook]]

<!-- backlinks:auto-end -->
