---
title: Agentic Scope Enforcement
category: methodology
tags:
- agentic
- scope
- mcp
- validation
- workflow
order: 51
---

# Agentic Scope Enforcement

Purpose: Keep AI agents and MCP-connected tools inside program scope. Deterministic gates prevent accidental out-of-scope requests that can result in program bans. Operational steps live in `skills/agentic-scope-enforcement-skill.md`.

## Workflow

1. Obtain the current program scope (hosts, APIs, exclusions).
2. Load the scope into a deterministic gate (huntleash or equivalent).
3. Configure the agent client or proxy so every outbound request is checked before it leaves the machine.
4. After the agent session, manually reproduce high-signal candidates from a clean session.
5. Apply the seven-question validation gate from [[Validation-Skill]] before any report.

Example configuration sketch:

```bash
# Pull scope (tool-specific)
huntleash --program "example-program" --platforms hackerone --output scope.json

# Proxy or hook then enforces the allow-list
# (exact flags depend on the tool version)
```

## Pitfalls

- Treating model-generated “I stayed in scope” as sufficient.
- Naïve string filters that miss hex IPs, userinfo, or CNAME tricks.
- Leaving the gate disabled after a short test.
- Submitting unverified agent output (platforms explicitly penalize this).

## Sources

- https://github.com/zwanski2019/huntleash
- https://github.com/zwanski2019/forkgap
- https://github.com/zwanski2019/patchsiblings
- 
- https://xhack.io/blog/ai-bug-bounty-policy

Related: [[AI-Agentic-Workflows|agentic workflows]], [[Recon-Methodology|recon methodology]], [[MCP-Security|MCP security]], [[Validation-Skill|validation skill]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[mcp-security\|MCP Security]]
- [[recon-methodology\|Recon Methodology]]
- [[validation-skill\|Validation Skill]]

<!-- backlinks:auto-end -->
