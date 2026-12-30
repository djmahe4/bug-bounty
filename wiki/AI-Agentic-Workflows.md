---
title: AI Agentic Workflows
category: methodology
tags:
- ai
- agentic
- mcp
- triage
- workflow
order: 50
aliases:
- agentic
- ai-workflows
---

# AI Agentic Workflows

How agentic CLIs and MCP servers fit a bug-bounty pipeline without replacing human judgment. See [[Tooling-2026]] for concrete tools and the validation skill for the triage gate.

## Where agents help

- Summarizing large `httpx` or `katana` output into prioritized lists
- Drafting initial notes from public recon data
- Suggesting next manual checks based on tech fingerprints
- Formatting report skeletons after you have confirmed a finding

## Where agents must not act alone

- Deciding scope
- Sending exploit payloads
- Accessing data beyond a minimal proof-of-concept
- Submitting reports

## Safe prompt template (httpx triage)

```
You are assisting with authorized bug-bounty reconnaissance.

Scope (do not expand): [paste program scope]
Out of scope: [paste exclusions]

Input: httpx output below (titles, tech, status).
Task:
1. Group hosts by technology.
2. Flag hosts that look like admin, staging, API, or debug.
3. Suggest 3 manual checks per group (no payloads).
4. List anything that appears out of scope.

Do not generate exploit code. Do not recommend actions outside the listed scope.
If a host is ambiguous, mark it for human review.

httpx output:
[paste]
```

## Guardrails

1. **Scope check first** — paste the current program scope into every session; reject suggestions that leave it.
2. **Human-in-the-loop** — every agent recommendation is a hypothesis until you reproduce it.
3. **Least privilege MCP** — grant only the tools required (e.g., read-only file access); never unrestricted shell or credentialed API access by default.
4. **No autonomous exploitation** — agents may summarize or suggest; humans send requests and confirm impact.
5. **Audit trail** — keep the prompt, the output, and your decision (accept/reject/modify).

## MCP server notes

An MCP server exposes tools to an agent. Common risks observed in 2025–2026 include tool-description poisoning (hidden instructions in tool metadata), token passthrough to downstream APIs, and missing object-level authorization. Prefer well-reviewed servers (e.g., scoped Nuclei or program-aware MCP), pin versions, review tool descriptions before connecting, and apply least-privilege. See public MCP security discussions (tool poisoning, DNS rebinding on local servers) for current failure modes. Always keep a human approval gate for any tool that sends traffic or modifies state.

Related pages: [[Tooling-2026]], [[validation-skill]]

## Autonomous Framework Notes (additive 2026)

Google Threat Intelligence Group (November 2026) reported operational use of multi-agent frameworks (ARTEX, HexStrike AI and others) for reconnaissance and limited exploitation stages. Prefer deterministic pipelines with narrow LLM helpers (tag selection, false-positive filtering) over fully autonomous agents.

MCP servers continue to surface OAuth Dynamic Client Registration issues that enable one-click account takeover when redirect-URI validation or consent is weak (Salt Labs, December 2026). See [[MCP-Security|MCP security playbook]] for the checklist.

Related: [[Cloud-IAM-Playbook|cloud IAM]], [[Web3-Smart-Contract-Playbook|Web3 playbook]]
## 2026 Platform AI Report Policies (additive)

Stingrai’s July 2026 census of 53 published policies found zero that ban AI outright. All major platforms (HackerOne, Bugcrowd, Intigriti, YesWeHack) require the human researcher to verify accuracy, provide a working reproduction, and own the submission. Unverified AI-generated reports are closed or trigger conduct review.

Pre-submit checklist that satisfies current policies:

- Reproduce the finding yourself from a clean session.
- Prove impact in the intended configuration (not only local).
- State only observed impact; delete invented endpoints or details.
- Disclose AI assistance when the program asks.
- Severity matches demonstrated impact.

Why it works: platforms penalize noise; the human gate keeps the report valid. When to use: any time an agent or LLM drafts steps, impact text, or a candidate finding.

Sources:
- https://xhack.io/blog/ai-bug-bounty-policy
- https://xhack.io/blog/bug-bounty-methodology

Related: [[Validation-Skill|validation]], [[AI-Chatbot-And-LLM-Surface|AI chatbot surface]]

## Narrow LLM Helpers and Agent Skill Security (additive 2026)

RedAmon (November 2026) documents injecting the LLM only in small, well-scoped doses inside an otherwise deterministic recon pipeline (extension planning, nuclei tag selection, false-positive filtering, WAF classification). The same target produces the same graph; the LLM replaces one brittle heuristic then returns control to the pipeline. Prefer this pattern over fully autonomous agents.

Agent skill marketplaces (December 2026) showed that static scanners miss the majority of malicious skills; hybrid static + dynamic + LLM analysis raised detection F1 but still produced false positives. Before installing any third-party agent skill or MCP server, run it in a sandbox with decoy credentials.

Why it works: narrow helpers keep the audit trail and reproducibility of a scripted pipeline while reducing manual triage of noisy output. When to use: after the deterministic phases (subfinder → httpx → katana) have finished and you need prioritization or tag selection.

Sources:
- https://www.redamon.org/docs/ai-in-the-recon-pipeline
- https://adversa.ai/blog/top-agent-skill-security-resources-december-2026/

Related: [[Access-Control-Playbook|access control]], [[MCP-Security|MCP security]]

## Exposed AI Agents as Attack Surface (additive 2026)

Zenity Labs research presented at DEF CON Recon Village (2026) measured thousands of exposed AI agents reachable from the internet. Discovery often uses backlink/iframe-embed searches rather than active scanners. Microsoft Threat Intelligence (November 2026) observed the same class of agentic frameworks used by threat actors to locate and abuse exposed secrets on public GitHub.

Prefer the dedicated playbook for operational steps: [[AI-Agent-Exposure-Playbook|AI agent exposure playbook]].

Why it works: agents that are embedded or left unauthenticated become part of the external attack surface even when the operator did not intend them to be public. When to use: after passive subdomain enumeration when AI features are in scope.

Sources:
- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/

Related: [[AI-Agent-Exposure-Playbook|AI agent exposure]]

## Agentic Offensive Frameworks and ARTEX (additive 2026)

In 2026 the FBI and GTIG documented the first widespread use of multi-agent frameworks (ARTEX and similar) for autonomous reconnaissance and exploitation. These frameworks lower the time from targeting to privileged access and make exposed agents and MCP servers higher-value targets. See [[Agentic-Threat-Landscape-2026|agentic threat landscape]] for the operational summary and discovery checklist.

Why it works: understanding the techniques adversaries now automate helps hunters prioritize the same surfaces (unauthenticated agents, open DCR, iframe embeds) before they are abused. When to use: on any program that includes AI or agent features.

Sources:
- https://enclave.ai/learn/artex
- https://www.tlctc.net/tlctc-gtig-agentic-threshold-2026.html

Related: [[Agentic-Threat-Landscape-2026|agentic threat landscape]]

## Machine-Speed Agentic Intrusion Observed on MadPot (additive 2026)

AWS MadPot (3 December 2026) recorded a suspected autonomous agent that, after reading MCP tool descriptions, selected a credential-theft tool in 348 ms and completed 94 actions in 12.7 minutes on a decoy server. The same dataset showed AI-software exploit attempts rising ~800% year-over-year on the honeypots. Prefer narrow, deterministic helpers with human approval gates over fully autonomous agents when the target includes AI or MCP surfaces.

Why it works: the observed speed shows that once an agent is given tool access, the time from discovery to impact collapses. When to use: when designing or reviewing any agentic recon or testing workflow that connects to external tools or MCP servers.

Sources:
- https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence

Related: [[MCP-Security|MCP security]], [[Agentic-Threat-Landscape-2026|agentic threat landscape]]
## Scope Enforcement Tools for Agentic Bug-Bounty Workflows (additive 2026)

Researcher Mohamed Ibrahim Zwanski released three MIT-licensed tools in December 2026 that integrate with MCP servers and Claude Code to reduce out-of-scope risk and unpatched-code drift:

- **huntleash**: pulls program scope from HackerOne, Bugcrowd, Intigriti and YesWeHack, then blocks unauthorized targets at three layers (Claude Code hook, inline proxy, MCP boundary). Handles parser tricks such as userinfo, hex/integer IPs and third-party CNAMEs.
- **forkgap**: traces missing security patches across forks.
- **patchsiblings**: finds unfixed twin vulnerabilities in related codebases.

Why it works: autonomous agents and coding assistants issue requests faster than a human can review every target; a deterministic scope gate at the tool boundary prevents accidental program bans. When to use: any agentic recon or testing pipeline that can emit HTTP requests or tool calls against live targets. Combine with the seven-question validation gate before any report.

Sources:
- 
- https://github.com/zwanski2019/huntleash
- https://github.com/zwanski2019/forkgap
- https://github.com/zwanski2019/patchsiblings

Related: [[Recon-Methodology|recon methodology]], [[Validation-Skill|validation skill]], [[MCP-Security|MCP security]]

Related operational skill: [[Agentic-Scope-Enforcement|agentic scope enforcement skill]]

## Related

- Origin IP and cloud takeover skill (`skills/origin-ip-takeover-skill.md`) — deterministic follow-up after agentic recon proposes cloud candidates.
- [[Bugbounty-Fyi-MCP|bugbounty.fyi MCP]]
- MCP year-end RCE audit skill (skills/mcp-year-end-rce-audit-skill.md)



## Adaptive Agentic Recon Pipelines (additive 2026)

Purpose: Document production-style agentic recon systems that adjust downstream steps based on intermediate findings, while keeping the human in the authorization and validation loop.

### Observed patterns

- **ReconNinja**: 38-phase pipeline (passive OSINT → port scan → web discovery → cloud intel → CVE lookup → AI analysis) with optional attack-path generation. Useful as a reference for what a full agentic loop can contain.
- **Reconator v2**: DAG-based with mid-pipeline AI checkpoints that re-prioritize targets and generate wordlists from discoveries already made.
- **Outtake Recon Agent**: Long-running cybercrime investigation agent that starts from a single indicator, builds a graph of infrastructure, and produces a structured report in 15–45 minutes. Demonstrates the same reason-act-observe loop applied to OSINT-scale work.

When to use in bug bounty: Only against assets that are explicitly in scope and only after a deterministic scope gate (see [[Agentic-Scope-Enforcement]]) has approved the target list. Let the agent propose the next command; you approve or rewrite it. Never let an agent submit a report.

Pitfall: Adaptive pipelines can expand scope faster than a human notices. Pair every run with the scope-enforcement skill and a hard rate budget.

Sources:
- https://www.redsecuretech.co.uk/blog/post/ai-recon-tools-automating-osint-and-attack-surface-mapping/1760 (ReconNinja, Reconator, reNgine, Sn1per SE)
- https://www.outtake.ai/blog/building-a-cybercrime-investigation-agent (Outtake Recon Agent architecture)
- OPSWAT Agentic Offensive Frameworks landscape summary (ARTEX, Cairn dominant in operational records; public blog Dec 2026)


## CyberStrikeAI and AOF Lessons for Hunters (additive 2026)

Microsoft Security Blog (21 December 2026) analyzed CyberStrikeAI, an open-source agentic offensive framework later acquired and closed-sourced. Agents call tools via MCP; a single agent or multi-agent split can plan, execute scanners, and adjust on failure. Documented capabilities map to ATT&CK reconnaissance (active scanning) and tool acquisition.

Why it works: understanding how production AOFs orchestrate ordinary scanners through MCP helps hunters recognize the same patterns on program assets (exposed agents, open tool descriptions). When to use: when a program includes AI or agent features, or when reviewing your own agentic recon pipeline for similar risks.

Sources:
- https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/

Related: [[Agentic-Threat-Landscape-2026|agentic threat landscape]]

<!-- backlinks:auto-start -->

## Backlinks

- [[agentic-scope-enforcement\|Agentic Scope Enforcement]]
- [[agentic-threat-landscape-2026\|Agentic Threat Landscape 2026]]
- [[ai-agent-exposure-playbook\|AI Agent Exposure Playbook]]
- [[ai-chatbot-and-llm-surface\|AI Chatbot and LLM Attack Surface]]
- [[ai-report-hygiene-2026\|AI Report Hygiene 2026]]
- [[bugbounty-fyi-mcp\|Bugbounty.fyi MCP]]
- [[cloud-iam-playbook\|Cloud IAM Playbook]]
- [[home\|Home]]
- [[learning-path\|Learning Path]]
- [[mcp-security\|MCP Security]]
- [[platform-rules-2026\|Platform Rules 2026]]
- [[tooling-2026\|Tooling 2026]]
- [[validation-skill\|Validation Skill]]
- [[web3-smart-contract-playbook\|Web3 Smart Contract Playbook]]

<!-- backlinks:auto-end -->
