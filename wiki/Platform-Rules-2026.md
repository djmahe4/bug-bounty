---
title: Platform Rules 2026
category: methodology
tags:
- platforms
- hackerone
- bugcrowd
- severity
- validation
order: 56
---

# Platform Rules 2026

Purpose: Consolidated 2026 platform changes that affect report validity, severity scoring, and AI-assisted submissions. Use this page before every submission.

## Key Rules

### HackerOne
- Severity becomes a required field on bug-bounty, VDP, and challenge programs from 21 September 2026 (programs may opt out).
- Supports custom CVSS 3.0, standard CVSS 3.1, and CVSS 4.0.
- Reputation starts at 100; invalid or spam reports reduce it and can limit submission rate or private invitations.

### Bugcrowd
- March 2026 rules place accounts with repeated invalid reports under review.
- Ten consecutive invalid reports can trigger a 30-day suspension if submissions appear automated or unvalidated.
- Ten total invalid reports require identity verification before further submissions.
- CVSS 4.0 support added April 2026.

### Common AI Policy
No major platform bans AI assistance outright. All require the human researcher to verify accuracy, provide a working reproduction, and own the submission. Unverified AI-generated reports are closed or trigger conduct review.

## Pre-Submit Checklist

1. Reproduce the finding yourself from a clean session.
2. Confirm asset and bug class are in scope.
3. State only observed impact; do not invent endpoints or details.
4. Select severity that matches demonstrated impact (required on many HackerOne programs).
5. Disclose AI assistance when the program asks.
6. Redact tokens and PII; keep the PoC minimal.

Why it works: platforms now attach penalties to unvalidated or AI-only submissions. When to use: immediately before drafting or submitting any report.

## Sources

- https://xhack.io/blog/bug-bounty-methodology
- https://xhack.io/blog/bug-bounty-platforms-compared
- https://abhihackz.com/blog/bug-bounty-2026-playbook

Related: [[Validation-Skill|validation]], [[AI-Agentic-Workflows|agentic workflows]], [[AI-Report-Hygiene-2026|AI report hygiene]]

## Severity Required and AI-Assisted Report Rules (additive 2026)

HackerOne documentation indicates severity becomes a required field on bug-bounty, VDP, and challenge programs from 21 September 2026 (programs may opt out). Researchers remain fully responsible for accuracy; AI tools are permitted for learning, recon, discovery, and report improvement but must not operate fully autonomously. Unverified or hallucinated claims are closed as not applicable and can trigger conduct review.

Curl’s VDP changed in October 2026: only HIGH and CRITICAL issues remain private on HackerOne; LOW and MEDIUM must be submitted as public GitHub issues.

Why it works: platforms now penalize volume of unvalidated AI-generated reports. When to use: before every submission that used any AI assistance.

Sources:
- https://xhack.io/blog/ai-bug-bounty-policy
- https://daniel.haxx.se/blog/2026/10/20/do-minor-curl-vulnerabilities-in-the-open/

Related: [[AI-Report-Hygiene-2026|AI report hygiene]]

## Bugcrowd Signal Quality Score (additive 2026)

Bugcrowd introduced Signal in December 2026: a private 0–100 score that measures research quality by impact rather than volume. Valid findings (Resolved or Unresolved) add signal, scaled by severity (higher severity adds more). Informational reports add a small amount. Not Applicable, Not Reproducible, and Out of Scope add noise (Out of Scope adds the most). Duplicates add nothing unless they are also noise. Everyone starts at 50. Signal drives throttling on Managed Bug Bounty programs: a score of 50 or below (with sufficient recent submissions) caps submissions at 6 per 7 days.

Why it works: platforms now reward depth and impact over volume of unvalidated reports. When to use: monitor your Signal before submitting batches of reports, and prefer high-impact validated findings.

Sources:
- https://www.bugcrowd.com/blog/introducing-signal-protect-triage-speed-and-reward-quality-research/
- https://docs.bugcrowd.com/researchers/managing-account/performance-metrics/signal/

Related: [[AI-Report-Hygiene-2026|AI report hygiene]], [[Validation-Skill|validation]]

## GitHub Bounty Volume and AI Validation Gate (additive 2026)

GitHub paid $967,280 in bug bounties between 1 January and 30 November 2026 (up from $756,278 for all of 2025) across 4,100 submissions. The program attributes part of the increase to more researchers and to AI reshaping vulnerability research. In response, GitHub requires a working proof of concept and asks researchers to validate model output before submission; unverified AI-generated candidates are treated as leads, not findings.

Why it works: platforms now explicitly gate AI-assisted submissions on human-verified reproduction. When to use: any time an agent or LLM produces a candidate finding for a program that accepts AI assistance.

Sources:
- https://dev.to/fredericktolliver/ai-assisted-bug-hunting-is-changing-triage-before-it-changes-the-vulnerability-count-539c

Related: [[AI-Report-Hygiene-2026|AI report hygiene]]



## Bug Slop Volume and HackerOne Code of Conduct (additive 2026)

An Originality.AI study (December 2026) documented rapid growth in probable AI-generated reports (“bug slop”). Apache Logging saw nearly tenfold growth in monthly report rate; Bugcrowd submission queues grew more than 334% over three weeks; HackerOne received 46,947 submissions in March 2026 (76% higher than March 2025). Of 16 public policies that addressed AI, 13 required some form of human verification. HackerOne’s Community Member Code of Conduct (updated) explicitly prohibits large-scale submission of low-signal or unverified reports, including misuse of AI tools, and lists enforcement from final warning to temporary ban to permanent ban.

Why it works: platforms now measure and penalize volume of unvalidated AI output. When to use: before submitting any report that used an LLM for drafting, discovery, or severity estimation.

Sources:
- https://originality.ai/blog/bug-slop-study
- https://www.hackerone.com/policies/code-of-conduct
- https://xhack.io/blog/ai-bug-bounty-policy

Related: [[AI-Report-Hygiene-2026|AI report hygiene]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-report-hygiene-2026\|AI Report Hygiene 2026]]
- [[bugbounty-fyi-mcp\|Bugbounty.fyi MCP]]
- [[mcp-security\|MCP Security]]
- [[nuclei-templates\|Nuclei Templates]]
- [[validation-skill\|Validation Skill]]

<!-- backlinks:auto-end -->
