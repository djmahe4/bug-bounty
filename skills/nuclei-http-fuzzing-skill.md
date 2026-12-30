---
title: Nuclei HTTP Fuzzing Skill
category: tooling
tags: [nuclei, fuzzing, templates, http]
order: 25
---

# Nuclei HTTP Fuzzing Skill

## 1. When to use

Use this skill when you have a live host list from recon and want to discover previously unknown issues (reflected XSS, SSTI, open redirects, injection candidates) that version- or CVE-specific templates will miss. Prefer after passive recon and live-host filtering, before manual deep-dive on high-value endpoints. Always stay inside program scope and rate limits.

## 2. Prerequisites

- Nuclei installed and templates updated (`nuclei -update-templates`).
- A scoped list of live URLs (from httpx or equivalent).
- Understanding of Nuclei HTTP fuzzing syntax (part, type, mode, payloads).
- Lab or low-value target for first validation of any custom template.
- Program rules checked for automated scanning limits.

## 3. Workflow (numbered, commands)

1. Update templates and confirm the fuzzing examples are available.
   ```
   nuclei -update-templates
   ```
2. Start with the official basic reflection XSS example (or your own copy) against a single lab host.
   ```
   nuclei -t /path/to/fuzz-reflection-xss.yaml -u https://lab.example.com -rate-limit 10
   ```
3. For SSTI candidates, use a template that computes a known product of two random integers and looks for the result in the body.
4. Expand to your live-host list only after the template produces clean matches on the lab and zero matches on a known-good negative host.
   ```
   nuclei -t fuzz-templates/ -l live.txt -rate-limit 5 -bulk-size 10 -o fuzz-results.txt
   ```
5. Manually confirm every hit: reproduce the request, verify the payload is reflected/executed in a meaningful context, and capture evidence with two accounts if access-control related.
6. Discard or downgrade any finding that cannot be turned into a minimal, safe proof of impact.

## 4. Quality gate (measurable)

- Template validates: `nuclei -validate -t <template.yaml>` exits 0.
- Lab positive: at least one expected match on a deliberately vulnerable lab endpoint.
- Lab negative: zero matches on a hardened or out-of-scope control host.
- Live run: every reported hit has a saved request/response pair and a one-sentence impact statement before it is considered a candidate.
- No more than the program’s documented rate limit is exceeded.

## 5. Common pitfalls

- Treating a reflection match as a confirmed XSS without checking context (HTML, attribute, JS) and encoding.
- Running broad fuzzing templates against production without rate limits or scope gates.
- Using payloads that modify state or that the program explicitly forbids.
- Forgetting `stop-at-first-match` or proper matchers-condition, producing noisy output.
- Submitting unvalidated fuzz hits; platforms penalize low-signal volume.

## 6. Sources

- https://nuclei.mintlify.app/template-guide/http/http-fuzzing (official HTTP fuzzing guide)
- https://github.com/projectdiscovery/nuclei-templates
- https://blog.cyberdesserts.com/write-nuclei-templates/ (condition-based starter patterns)

Related: [[Nuclei-Templates|Nuclei templates]], [[Nuclei-Condition-Templates|condition templates]]
