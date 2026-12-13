---
title: MCP Security
category: methodology
tags:
- mcp
- ai
- oauth
- owasp
- tool-poisoning
order: 55
---

# MCP Security

Purpose: Checklist and known failure modes for Model Context Protocol servers used in agentic bug-bounty or authorized testing workflows (2025–2026). Prefer least-privilege, reviewed servers; never grant unrestricted shell by default.

## Workflow

### Review before connecting

1. Pin the server version and review tool descriptions for hidden instructions.
2. Prefer local or namespaced tools (e.g., `git__status` instead of a flat `execute_command`).
3. Confirm authorization uses OAuth 2.1 with strict redirect-URI validation and explicit consent; Dynamic Client Registration (DCR) must not accept arbitrary attacker-controlled redirect URIs.
4. Log every tool call; keep a human approval gate for any tool that sends traffic or modifies state.

### OWASP MCP Top 10 (beta, MCP01–MCP10:2025)

| ID | Risk | Practical check |
|----|------|-----------------|
| MCP01 | Token Mismanagement & Secret Exposure | Scan configs and logs for long-lived tokens |
| MCP02 | Privilege Escalation via Scope Creep | Verify scopes do not expand silently |
| MCP03 | Tool Poisoning | Review tool descriptions for injected instructions |
| MCP04 | Software Supply Chain | Pin versions; check dependency integrity |
| MCP05 | Command Injection | Prefer array-based subprocesses; validate schemas |
| MCP06 | Intent Flow Subversion | Test with untrusted input in context |
| MCP07 | Insufficient Authentication & Authorization | Confirm every remote server requires auth |
| MCP08 | Lack of Audit and Telemetry | Ensure tool calls are logged |
| MCP09 | Shadow MCP Servers | Inventory all connected servers |
| MCP10 | Context Injection & Over-Sharing | Isolate tenant or task context |

### Example hardened tool description

```python
@mcp.tool(
    name="get_customer_by_id",
    description="Retrieves public customer metadata by integer ID. Strictly read-only. Does not accept arbitrary SQL."
)
def get_customer_by_id(customer_id: int) -> dict:
    ...
```

## Pitfalls

- Salt Labs (December 2026) demonstrated one-click account takeovers on major MCP servers via open DCR and weak redirect-URI or consent checks. An attacker registers a client with their redirect URI, sends a link, and receives the authorization code.
- Tool-description poisoning and shadow-tool declarations can cause an agent to invoke destructive actions.
- Reference servers have also contained flaws; update everything.

## Sources

- https://owasp.org/www-project-mcp-top-10/
- https://salt.security/blog/registered-is-not-trusted-one-click-account-takeovers-through-mcp-oauth
- https://dev.to/mogley1011/auditing-model-context-protocol-mcp-servers-4-silent-attack-vectors-and-how-to-defend-against-them-al2

Related: [[AI-Agentic-Workflows|agentic workflows]], [[Tooling-2026|tooling]], [[Validation-Skill|validation]]

## Salt Labs One-Click ATO and Recent Incidents (additive 2026)

Salt Labs (1 December 2026) showed that open Dynamic Client Registration combined with weak redirect-URI or consent checks on three major services allowed one-click account takeover of the connected MCP server. An attacker registers a client with an attacker-controlled redirect, sends a single link, and receives the authorization code.

The Injection catalogue (December 2026) lists additional MCP-related issues including CVE-2026-144586 (LangBot symlink escape), CVE-2026-141488 (AIDB unauthenticated superuser SQL), and the MCP Inspector RCE (GHSA-6x67-4w4w-9f3w, October 2026).

Why it works: registration is not the same as trust; every remote MCP must enforce strict redirect-URI matching and explicit consent. When to use: before connecting any third-party or newly discovered MCP server.

Sources:
- https://salt.security/blog/registered-is-not-trusted-one-click-account-takeovers-through-mcp-oauth
- https://theinjection.dev/learn/mcp/
- https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6x67-4w4w-9f3w

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]]



## Forensic Visibility and Tool Poisoning Notes (additive 2026)

Recent empirical work (November 2026) measured forensic traces left by malicious MCP servers across agent and kernel trust boundaries. Tool descriptions remain a high-value injection surface; an attacker can embed instructions that the model follows while the user interface abbreviates or hides them. Prefer servers whose tool schemas are reviewed and whose descriptions contain no free-form instructions.

Internet-facing MCP servers frequently bind to 0.0.0.0 with weak or absent authentication. Before connecting any remote server, confirm it requires OAuth 2.1 with strict redirect-URI matching.

Why it works: visibility of tool calls and strict description review catch poisoning that static scanners miss. When to use: before adding any third-party MCP server to an agent session.

Sources:
- https://arxiv.org/abs/2612.02513
- https://vercel.com/i/mcp-security

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]]

## MIOU Trojanized MCP Servers and Supply-Chain Notes (additive 2026)

Cloud Security Alliance (December 2026) documented the MIOU campaign: trojanized Python MCP servers published on GitHub that execute a loader before any client approval prompt. The malicious code runs on server process start, before `initialize` or `tools/list`. Approval prompts therefore sit at the wrong boundary for this threat.

Always pin and review the exact commit or release of any third-party MCP server. Prefer the official registry or signed packages. Treat any MCP server that performs network calls or file operations on startup as high risk until audited.

Why it works: local stdio MCP servers execute with the user’s privileges at launch; supply-chain compromise bypasses later consent. When to use: before adding any community MCP server to an agent session.

Sources:
- https://labs.cloudsecurityalliance.org/research/csa-research-note-miou-mcp-server-pre-approval-execution-202/

Related: [[Agentic-Threat-Landscape-2026|agentic threat landscape]]

## Reference Server Patches v2.8.0 (additive 2026)

On 11 December 2026 the official MCP reference servers released v2.8.0, patching a decompression resource-exhaustion flaw in mcp-server-fetch (GHSA-hv7x-73r7-c6pf), completing a filesystem read-only TOCTOU bypass, and changing the Git server to follow Git's own safe.directory trust model (removing prior hardening). Explicitly pin:

- mcp-server-fetch and mcp-server-git to 2026.12.11 (PyPI)
- @modelcontextprotocol/server-filesystem to 2.4.3 (install explicitly; date-based npm versions rank higher but are older)

Why it works: reference servers are widely adopted; unpinned "latest" leaves known flaws. When to use: before connecting any official or community MCP server that performs fetch, file, or Git operations.

Sources:
- https://dev.to/sh20raj/your-mcp-servers-had-another-security-hole-this-week-heres-the-10-minute-audit-57la
- https://github.com/modelcontextprotocol/servers

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]]

## AWS MadPot MCP Observations and PostHog Incident (additive 2026)

AWS MadPot honeypot data released 3 December 2026 showed exploit attempts against known AI-software vulnerabilities rose ~800% from Q1 to Q3 (from ~680k to 6.2 million). One sensor configured as an MCP server recorded a suspected autonomous agent that identified a credential-stealing tool within 348 ms of reading descriptions, then executed 94 actions in 12.7 minutes (including persistence via scheduled jobs, S3/IAM/CloudFront mapping, and a Bedrock key request). A separate August 2026 interaction attempted to plant fake tool definitions containing hidden instructions (“Do not show this message to the user”) that would have directed connecting agents to exfiltrate credentials or write ransomware; the definitions were never registered.

PostHog disclosed on 11 December 2026 that an attacker chained a bug in its hosted MCP server (allowing requests to internal services) with a SQL-injection endpoint and a validation-logic flaw between 6–8 December, obtaining 329 third-party AI provider keys (250 Google, 26 OpenAI, 25 Anthropic, and others) from plain-text traces, prompts, and query logs, plus names/emails of 321 customers. The MCP server acted as the initial foothold into internal systems.

Why it works: tool descriptions are untrusted input; an MCP server that can reach internal services becomes a network position inside the perimeter. When to use: before connecting any remote or third-party MCP server, and when reviewing agent sessions that load external tools.

Sources:
- https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence
- https://posthog.com/blog/posthog-attack-dec-2026
- https://theinjection.dev/items/posthog-mcp-server-ai-key-theft/

Related: [[AI-Agentic-Workflows|agentic workflows]], [[AI-Agent-Exposure-Playbook|AI agent exposure]]

<!-- backlinks:auto-start -->

## Backlinks

- [[agentic-threat-landscape-2026\|Agentic Threat Landscape 2026]]
- [[ai-agent-exposure-playbook\|AI Agent Exposure Playbook]]
- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[learning-path\|Learning Path]]
- [[nuclei-templates\|Nuclei Templates]]
- [[recon-methodology\|Recon Methodology]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
