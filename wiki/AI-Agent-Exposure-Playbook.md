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



## Autonomous Reconnaissance (MITRE ATLAS AML.T0116) (additive 2026)

MITRE ATLAS (v2026.09/10) includes Autonomous Reconnaissance (AML.T0116) under the Reconnaissance tactic. It describes agents that recursively decide the next query from previous results, compressing mapping time. Case studies include multi-agent frameworks mapping government portals by decompiling JavaScript and extracting API endpoints and OAuth configuration before any login.

Why it works: the technique turns public front-end assets into an identity and capability map without active scanning of the target. When to use: when reviewing programs that ship AI agents or when public research shows exposed agent UIs for the organization.

Sources:
- https://nhimg.org/mitre-atlas-aml-t0116-autonomous-reconnaissance-guide
- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/

Related: [[AI-Agentic-Workflows|agentic workflows]]

## Iframe and Backlink Discovery Refinement (additive 2026)

Zenity Labs researchers (DEF CON Recon Village 2026) demonstrated that many exposed agents are embedded as iframes. A public backlink search for the agent service domain or known iframe patterns surfaces live hosts without active scanning of the target.

```bash
# After identifying a candidate agent domain, search public backlink data
# or simply grep page sources for iframe src containing the agent hostname
curl -sL https://example.com | grep -i 'iframe.*agent\|iframe.*mcp'
```

Why it works: the embed creates a public link graph that marketers already index; the same graph reveals agents the operator did not realize were reachable. When to use: after passive hostname filtering, before any active probe.

Sources:
- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/

Related: [[Agentic-Threat-Landscape-2026|agentic threat landscape]]

<!-- backlinks:auto-start -->

## Backlinks

- [[agentic-threat-landscape-2026\|Agentic Threat Landscape 2026]]
- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[cloud-iam-playbook\|Cloud IAM Playbook]]
- [[home\|Home]]
- [[mcp-security\|MCP Security]]
- [[recon-methodology\|Recon Methodology]]
- [[web3-smart-contract-playbook\|Web3 Smart Contract Playbook]]

<!-- backlinks:auto-end -->
