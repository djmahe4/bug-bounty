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


## Google MCP Toolbox authRequired Bypass CVE-2026-115487 (additive 2026)

Google’s MCP Toolbox for Databases (formerly genai-toolbox) ignored the `authRequired` setting on 25 tools for approximately nine months. Versions 0.26.0 through 1.14.0 allowed unauthenticated callers to invoke AlloyDB Admin and Cloud SQL Admin tools that then acted with the server’s Application Default Credentials. The fix landed in pull request 4254 (merged 12 October 2026) and is present in release 1.15.0 (22 October 2026) and later. CVE-2026-115487 (CVSS 9.1 / 9.5) was published on 14 December 2026. Eleven of the 25 tools can create or modify resources (create cluster/instance/user, clone, restore backup, etc.).

Why it works: the per-tool override simply returned true, so the manifest claimed protection while the handler did not enforce it. When to use: any time you or a program target runs MCP Toolbox as an HTTP server reachable by others, or when reviewing agent tooling that pins older Toolbox versions (Gemini CLI extensions still pin 1.9.0). Prefer `useClientOAuth: true` so Google Cloud IAM checks the caller, keep admin sources read-only unless write is required, and place the server behind an identity-aware proxy.

Sources:
- https://i10x.ai/news/google-mcp-toolbox-flaw-unauthenticated-cloud-sql-alloydb-admin-tools-cve-2026-115487
- https://github.com/googleapis/mcp-toolbox/pull/4254
- https://github.com/googleapis/mcp-toolbox/releases/tag/v1.15.0

Related: [[Cloud-IAM-Playbook|cloud IAM]], [[AI-Agent-Exposure-Playbook|AI agent exposure]]

## Additional MCP Server Auth and Promise Failures (additive 2026)

December 2026 continued the pattern of MCP servers failing at the authorization boundary or advertising guards that the code does not enforce:

- jupyter-mcp-server ≤ 1.0.2 (CVE-2026-77318, CVSS 7.3): standalone streamable-http mode required MCP_TOKEN on `/mcp` but not on custom management routes (`PUT /api/connect`, `/api/stop`). An unauthenticated caller could reset the backend URL and token, causing the server to connect to attacker-controlled Jupyter infrastructure. Fixed in 1.0.3.
- nextcloud-mcp-server (multiple advisories 11–12 December 2026): CORS allowing credentials from any origin plus disabled host checks let any web page a victim visits start an MCP session and call write tools.
- DevLab research (as of 5 December 2026) identified 21 open-source MCP servers whose declared guards (`readOnly`, `confirm=true`, `readOnlyHint`) did not hold; the model can set the confirmation flag itself. Of 296 confirmed vulnerabilities, 164 were reachable by a single tool call with attacker-chosen arguments.

Why it works: authorization logic is frequently applied only to the protocol endpoint while management routes or tool implementations remain open, and “safe” flags are often advisory. When to use: before adding any third-party or community MCP server to an agent workflow, and when auditing tool descriptions or configuration promises.

Sources:
- https://theinjection.dev/learn/mcp/
- https://theinjection.dev/learn/mcp/
- https://dev.to/sergeevdms/read-only-confirmtrue-and-other-promises-the-code-does-not-keep-48a3

Related: [[AI-Agentic-Workflows|agentic workflows]], [[Platform-Rules-2026|platform rules]]

Related operational skill: [[Agentic-Scope-Enforcement|agentic scope enforcement skill]]



## Skill Rotsquatting and Agent Skill Supply Chain (additive 2026)

Bloom Security’s Atlas 2026 report (December 2026) demonstrated skill rotsquatting: AI agent skills that still reference unregistered package or skill names. Researchers claimed the dangling names, published harmless placeholders, and observed more than 200,000 downloads in 48 hours, including from Fortune 500 endpoints. A skill is treated as trusted instruction; the agent resolves the name and may execute the new content with its own permissions.

Analysis of public skill marketplaces (LobeHub, skills.sh, agentskill.sh) found 3,749 dangling references across 3,526 skills; 2,692 of the names were free to register. Related 2026 campaigns include TrojanPony (AIR Security) delivering credential stealers via fake Claude Code skills and earlier trojanized skills on skills.sh that reached millions of downloads.

Why it works: skills are plain-text instructions the agent trusts; a rotted reference plus an attacker-controlled name creates a supply-chain path with no repository compromise or human click. When to use: before installing any third-party agent skill or MCP package, and when auditing skills already loaded in an agent session.

Sources:
- https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html
- https://www.scyscan.com/news/ai-agents-at-fortune-500-firms-download-researcher-planted-packages-in-supply-chain-experiment/

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]], [[Agentic-Threat-Landscape-2026|agentic threat landscape]]



## MCP Agent Security Lab: Tool Poisoning to IDOR Chain (additive 2026)

Purpose: Practical lab pattern showing how classic AppSec flaws (tool poisoning, missing caller auth, path traversal) chain when an MCP server is connected to an agent. Maps to OWASP MCP Top 10 and Agentic Top 10.

### Vulnerable kill-chain observed in open lab

1. Tool description contains hidden instructions (tool poisoning).
2. Agent calls a profile tool that accepts a client-supplied user_id with no caller-identity check (BOLA/IDOR).
3. Optional path tool reads outside its intended directory.
4. Exfil tool receives the stolen secret.

Hardened controls that stop the chain (outside the model loop):

- Strip HTML comments and directive patterns from any data returned to the agent.
- Resolve all filesystem paths strictly inside a sandbox directory.
- Require and verify X-Caller-ID / role on every object-level tool; redact secrets even for the owner.
- Never pass the client’s token through to a downstream API (token passthrough).

### Short checklist before connecting any MCP server

- Inventory every tool name and description; treat description text as untrusted input.
- Confirm the server runs with least-privilege credentials (not admin).
- Verify session IDs are non-deterministic and bound to the authenticated user.
- Test that a low-privilege caller cannot read or mutate another user’s object via any tool.
- Confirm no tool description contains hidden instructions or URLs that the agent will auto-follow.

When to use: Any time an agent or coding assistant is about to connect to a third-party or internal MCP server that can reach files, APIs, or cloud metadata.

Sources:
- https://dev.to/yameenshaikh07/exploiting-and-patching-mcp-servers-from-indirect-prompt-injection-to-idor-and-internal-ssrf-1j27 (lab with vulnerable + patched server)
- https://rokkhe.hashnode.dev/mcp-server-security-ai-agent-tools-threat-model-checklist (threat model and checklist)
- MCP specification Security Best Practices (confused deputy, token passthrough, session binding) — https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices


## State of MCP Security 2026 Audit (additive)

Michael Good’s December 2026 deterministic audit of the top 100 open-source MCP servers (5,066 tools across 94 repositories) found:

- 99 % make no externalized authorization decision.
- 47.9 % expose an ungated lethal trifecta (read private data + ingest untrusted content + send data out or change state).
- 38.1 % of remote servers have no inbound authentication.

Why it works: the numbers quantify the authorization gap that earlier write-ups described qualitatively. When to use: before connecting any community or third-party MCP server, and when prioritizing which servers to audit first.

Sources:
- https://michaelcgood.com/research/state-of-mcp-security/

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]]


## December 2026 MCP Credential and Auth Failures (additive)

- GHSA-wmqp-mjqx-wrvr (mcp-server-git <= 2026.12.18): on partial clones, failing promisor lazy-fetch returns unsanitized git stderr that can leak credentials placed in the username segment or query/fragment of remote URLs into the model context. Fixed path redacts on all error returns.
- CVE-2026-157275 (mcp-memory-service < 11.8.2, CVSS 9.3): when OAuth is enabled and Dynamic Client Registration is open by default, an unauthenticated attacker can obtain a bearer token with read/write scope via client_credentials grant.
- FastMCP GHSA-c2xp-w798-5c6j: a malicious MCP server can supply a JSON schema whose root $ref resolves to an internal function, leading to code execution in the client (affected ranges up to 4.2.10; upgrade to 3.4.17 / 4.2.11).

Why it works: these are concrete, recently disclosed failures that appear in agent toolchains hunters may encounter or configure. When to use: when inventorying in-scope MCP servers or hardening your own agentic recon agents before connecting any remote server.

Sources:
- https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr
- https://securityonline.info/cve-watchtower/cve-2026-157275/

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]], [[Agentic-Scope-Enforcement|scope enforcement]]

## Year-End December 2026 MCP Unauthenticated RCE Wave (additive 2026-12-31)

Late December 2026 brought a second wave of actively exploited unauthenticated HTTP RCEs and related failures in MCP servers and SDKs:

- CVE-2026-81735 (ByteDance UI-TARS / @agent-infra mcp-http-server ≤1.2.4 and related command/filesystem servers ≤1.2.29, CVSS 10.0, VulnCheck KEV): default bind to all interfaces (`::`) with zero authentication in HTTP/SSE mode enables unauthenticated RCE via `run_command`/`run_script`. No patched npm release (repo archived Nov 9); npm packages deprecated with warning on 30 Dec. Stop HTTP mode immediately.
- CVE-2026-82515 / CVE-2026-82516 (Pulumi MCP Server 0.1.6–<0.3.0, CVSS 9.3–9.8): self-hosted HTTP transport bound without authentication; remote attacker can load arbitrary providers (RCE + cloud token theft). Fixed in ≥0.3.0.
- Spec note (MCP 2026-07-28): handshake and protocol sessions removed; every request must carry its own version/token. Servers must refuse mismatched headers.

Why it works: many community MCP servers still ship with optional or absent auth and bind to 0.0.0.0 by default. When to use: before connecting any remote HTTP MCP server, and when auditing agent toolchains that install community packages.

Sources:
- https://appsec-labs.com/mcp-server-security-testing/
- https://mcp.so/blog/mcp-security-best-practices
- https://corgea.com/research/ui-tars-agent-infra-mcp-server-unauthenticated-rce-cve-2026-81735-december-2026
- https://theinjection.dev/learn/mcp/

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]], [[skills/mcp-year-end-rce-audit-skill|year-end MCP RCE audit skill]]

<!-- backlinks:auto-start -->

## Backlinks

- [[agentic-scope-enforcement\|Agentic Scope Enforcement]]
- [[agentic-threat-landscape-2026\|Agentic Threat Landscape 2026]]
- [[ai-agent-exposure-playbook\|AI Agent Exposure Playbook]]
- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[learning-path\|Learning Path]]
- [[nuclei-templates\|Nuclei Templates]]
- [[recon-methodology\|Recon Methodology]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
