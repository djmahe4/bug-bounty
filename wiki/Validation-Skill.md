---
title: Validation Skill
category: methodology
tags:
- validation
- triage
- skill
order: 55
aliases:
- validation-skill
- validation
---

# Validation Skill (Wiki Summary)

Seven-question triage gate used before investing time in a full report. The operational skill lives in `skills/validation-skill.md`. Related operational pages: [[Recon-Methodology]] and [[AI-Agentic-Workflows]].

## The seven questions

1. Reproducible? — same result from a clean session at least twice.
2. In-scope? — asset and bug class explicitly allowed.
3. Exploitable? — not just a scanner hit or theoretical note.
4. Impact? — concrete “so what” for the program.
5. Duplicate? — searched recent reports and public write-ups.
6. Safe PoC? — minimal proof, no unnecessary data access or disruption.
7. Report-ready? — steps, evidence, and impact clear to a triager.

Answer “yes” to all seven before drafting a report. See the skill file for the full workflow and quality gate.

Related pages: [[Recon-Methodology]], [[AI-Agentic-Workflows]]

## 2026 Platform Rules for Validation (additive)

HackerOne documentation indicates severity becomes a required field on bug-bounty, VDP, and challenge programs from 21 September 2026 (programs may opt out). Bugcrowd March 2026 rules place accounts with repeated invalid reports under review. Multiple 2026 write-ups treat an AI-generated summary as a lead generator only; the human must reproduce the finding on the vendor’s production or approved environment.

Proof location affects rating:
- Local laptop / container only → often informational unless reachability is shown.
- Researcher-controlled deployment on the vendor platform → eligible, rated on demonstrated impact.
- Vendor production services → full severity (follow testing rules exactly).

Why it works: platforms now penalize unvalidated or AI-only submissions. When to use: before every report, after the seven questions are answered “yes”.

Sources:
- https://xhack.io/blog/bug-bounty-methodology
- https://abhihackz.com/blog/bug-bounty-2026-playbook

Related: [[Access-Control-Playbook|access control]]


## AI-Assisted Candidate Handling (additive 2026)

When an agent or scanner produces a candidate:

1. Treat the output as an unverified lead.
2. Reproduce the exact behavior from a clean session with your own accounts.
3. Confirm the asset and bug class are in scope.
4. Capture only the minimal evidence needed.
5. Run the seven questions; stop at the first no.

Why it works: platforms now explicitly require human verification; AI drafts that skip this step are rejected. When to use: after any automated or agentic step and before report drafting.

Related: [[AI-Agentic-Workflows|agentic workflows]], [[AI-Chatbot-And-LLM-Surface|AI chatbot surface]]


## Related
- [[Platform-Rules-2026|platform rules]]

## Related

[[AI-Report-Hygiene-2026|AI report hygiene]] — pre-submit checks for AI-assisted reports.

Related operational skill: [[Agentic-Scope-Enforcement|agentic scope enforcement]]

<!-- backlinks:auto-start -->

## Backlinks

- [[access-control-playbook\|Access Control Playbook]]
- [[agentic-scope-enforcement\|Agentic Scope Enforcement]]
- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[ai-chatbot-and-llm-surface\|AI Chatbot and LLM Attack Surface]]
- [[ai-report-hygiene-2026\|AI Report Hygiene 2026]]
- [[mcp-security\|MCP Security]]
- [[nuclei-condition-templates\|Nuclei Condition Templates]]
- [[platform-rules-2026\|Platform Rules 2026]]
- [[web3-smart-contract-playbook\|Web3 Smart Contract Playbook]]

<!-- backlinks:auto-end -->
