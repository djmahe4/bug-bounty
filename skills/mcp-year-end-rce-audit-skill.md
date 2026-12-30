---
title: MCP Year-End RCE Audit Skill
---

# MCP Year-End RCE Audit Skill

Operational workflow for checking late-December 2026 unauthenticated RCE and auth failures in MCP servers before connecting them to an agent session.

## 1 When to use

Before adding any remote HTTP/SSE MCP server or community package (especially UI-TARS / @agent-infra, Pulumi MCP, jupyter-mcp-server, or any server that binds to 0.0.0.0). Use when an agent toolchain installs new MCP tools or when reviewing exposed MCP endpoints discovered during recon.

## 2 Prerequisites

- Network access to the candidate MCP endpoint or package source.
- Ability to inspect package versions and bind addresses without executing untrusted code.
- Scope confirmation that the server or package is in-scope for the program (or is your own agent tooling).

## 3 Workflow (numbered, commands)

1. Identify candidate servers: look for HTTP listeners on non-localhost, npm/PyPI packages named *mcp-server*, or tool lists containing run_command / filesystem / provider-load tools.
2. Check version and bind: for npm packages run `npm view @agent-infra/mcp-server-commands version` (or equivalent) and confirm whether the process binds to `::` or 0.0.0.0.
3. Probe authentication: send an unauthenticated `tools/list` or management route (e.g., `/api/connect` on jupyter-mcp-server) and observe whether it succeeds.
4. If unauthenticated RCE is possible, do not execute; document the version, bind address, and missing auth only.
5. Prefer local stdio transports or servers that require OAuth 2.1 with strict redirect-URI matching.
6. Pin to known-good versions or remove the package if no fix exists (UI-TARS case).

## 4 Quality gate (measurable)

- Every candidate remote MCP has a recorded version and bind address.
- No unauthenticated tool call succeeded in the audit log.
- Either the server requires auth or it has been removed / replaced with a local alternative.
- Checklist signed off before the agent session loads the server.

## 5 Common pitfalls

- Assuming “demo” or “local” mode is safe; many packages default to all-interface binds.
- Trusting package deprecation warnings alone; still verify the running process.
- Testing the RCE yourself on a live program asset (out of scope and dangerous).
- Ignoring management routes that sit beside the main `/mcp` endpoint.

## 6 Sources (raw URLs)

- https://appsec-labs.com/mcp-server-security-testing/
- https://mcp.so/blog/mcp-security-best-practices
- https://corgea.com/research/ui-tars-agent-infra-mcp-server-unauthenticated-rce-cve-2026-81735-december-2026
- https://theinjection.dev/learn/mcp/
