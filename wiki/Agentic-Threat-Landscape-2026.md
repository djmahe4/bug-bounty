---
title: Agentic Threat Landscape 2026
category: methodology
tags:
- agentic
- artex
- threat-intel
- recon
- mitre-atlas
order: 35
---

# Agentic Threat Landscape 2026

Purpose: Give bug-bounty researchers a concise, operational view of how agentic offensive frameworks (especially ARTEX) and autonomous reconnaissance changed the 2026 threat surface. Understanding these shifts helps prioritize exposed AI agents, MCP servers, and high-value recon signals that adversaries now find in minutes rather than days.

## What changed in 2026

Google Threat Intelligence Group (GTIG) reported in November 2026 the first observed cases of threat actors using LLM frameworks to discover and exploit vulnerabilities with no human in the loop. MITRE ATLAS added techniques such as Autonomous Reconnaissance (AML.T0116). The FBI issued FLASH-20261113-001 on the ARTEX framework, noting malicious use since at least August 2026 and cases that reached privileged access in under three hours.

ARTEX is a multi-agent Go-based orchestrator that turns natural-language goals into sequences of standard tools (nmap, nuclei, sqlmap, etc.). Its original repository was taken down in October 2026 after rapid adoption, but forks, archives, and a commercial variant remain widely available. Researchers observed more than 1,600 publicly exposed ARTEX consoles.

Why it matters for hunters: the same agentic recon patterns that accelerate adversaries also leave detectable traces (iframe embeds, MCP OAuth endpoints, agent-related hostnames, unusual tool-chaining in logs). Programs with AI features are now higher-priority targets for both defensive validation and offensive discovery.

## Workflow for hunters

1. After normal recon ([[Recon-Methodology]]), filter live hosts for agent/MCP signals:

```bash
grep -iE 'agent|copilot|mcp|assistant|ai-|iframe' httpx.txt > agent_candidates.txt
```

2. Check certificate transparency and GitHub org for MCP or agent-related repositories.

3. For candidate hosts, review robots.txt, sitemap, and page source for iframe embeds pointing at agent endpoints (the backlink-search technique used by Zenity Labs researchers).

4. Cross-reference with known MCP OAuth registration endpoints and dynamic client registration (DCR) surfaces; see [[MCP-Security]].

5. Document any unauthenticated agent tools or excessive agency before testing impact (stay in scope).

## Checklist — Agentic exposure signals

- [ ] Hostnames or paths containing agent, mcp, copilot, assistant, or ai-
- [ ] iframe embeds of third-party agent services
- [ ] Exposed MCP tools/list or OAuth registration endpoints
- [ ] Public ARTEX-style consoles or similar multi-agent dashboards
- [ ] Certificate transparency entries for agent subdomains
- [ ] GitHub repositories mentioning MCP servers or agent skills tied to the organization

## Pitfalls

- Treating every “AI” subdomain as in-scope; confirm against the program’s asset list.
- Active probing of agent endpoints without explicit scope permission (many programs restrict automated or AI-assisted testing).
- Assuming absence of ARTEX-style tooling means low risk; the underlying recon techniques (asset search, nuclei, etc.) are unchanged and widely available.
- Over-reporting low-confidence agent discoveries without a clear impact or reproducible proof.

## Sources

- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/
- https://www.tlctc.net/tlctc-gtig-agentic-threshold-2026.html
- https://enclave.ai/learn/artex
- FBI FLASH-20261113-001 (public summaries, November 2026)

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]], [[AI-Agentic-Workflows|agentic workflows]], [[MCP-Security|MCP security]], [[Recon-Methodology|recon methodology]]



## Skill Rotsquatting Notes (additive 2026)

December 2026 research from Bloom Security showed that AI agent skills frequently contain dangling package or skill-name references. Claiming those names and serving content produced more than 200,000 downloads in 48 hours across enterprise endpoints. The same pattern appears in earlier 2026 skill-marketplace campaigns. For hunters this means agent skill marketplaces and package registries used by in-scope AI features are additional supply-chain surfaces to inventory (passively) and to avoid when configuring your own agents.

Why it works: the agent treats the skill text as instructions and resolves external names with its privileges. When to use: during agent exposure discovery and before loading any community skill into a testing agent.

Sources:
- https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html

Related: [[MCP-Security|MCP security]], [[AI-Agent-Exposure-Playbook|AI agent exposure]]


## ExtraHop Observations on Agentic Offensive Frameworks (additive December 2026)

ExtraHop Threat Labs examined publicly accessible directory listings (Hunt.io AttackCapture, 31 Oct–30 Nov 2026). Of 756 servers associated with nine agentic offensive frameworks, 237 contained recognizable traditional offensive tools. ARTEX appeared on 551 servers, CyberStrikeAI on 176; 53 servers carried tags for multiple frameworks. Reconnaissance scanners were the most common category, followed by tunnels/proxies. Nmap and ffuf appeared with six of the nine frameworks; Nuclei with five. Other staged tools included Chisel, Mimikatz, and Impacket.

Why it works: it shows agentic frameworks are frequently co-located with classic scanners rather than replacing them, giving hunters concrete signals (exposed tool directories, nuclei/nmap binaries) during passive agent discovery. When to use: when hunting for exposed agentic recon infrastructure or when reviewing the tooling surface of in-scope AI features.

Sources:
- https://gbhackers.com/agentic-ai-frameworks/

Related: [[AI-Agentic-Workflows|agentic workflows]], [[AI-Agent-Exposure-Playbook|AI agent exposure]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agent-exposure-playbook\|AI Agent Exposure Playbook]]
- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[mcp-security\|MCP Security]]
- [[recon-methodology\|Recon Methodology]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
