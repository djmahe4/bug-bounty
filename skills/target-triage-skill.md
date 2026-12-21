---
title: Target Triage Skill
category: methodology
tags:
- recon
- triage
- scope
- dmarc
- takeover
order: 21
---

# Target Triage Skill

## 1. When to use

Run this 30-minute filter on every new program or after a scope change, before investing in full subdomain enumeration or agentic recon. It answers: is this target worth deeper work, or should it be dropped?

Use when you have a domain list from the program page and want to surface cheap, high-hit-rate gaps (email auth, dangling CNAMEs, version leaks) that many hunters skip.

## 2. Prerequisites

- Program scope and rules already read and saved.
- Basic DNS tools (`dig`, `dnsx`) and a browser.
- Optional: `httpx` for live probing of a few hosts.
- Stay strictly inside listed assets.

## 3. Workflow (numbered, commands)

1. **Read scope and rules (5 min)**  
   Note in-scope domains, out-of-scope assets, rate limits, and any suspension notices. Drop the target if the only in-scope surface is outside your skill set (pure mobile binary, etc.).

2. **Cheap gaps first (10 min)**  
   - Email security:  
     ```bash
     dig +short TXT _dmarc.example.com
     dig +short TXT example.com | grep -E 'v=spf1|v=DMARC1'
     ```  
     A DMARC `p=none` on a domain that sends mail is often a valid finding.  
   - Subdomain takeovers: run a quick passive CNAME check on known subdomains for dangling S3/GCS/Azure/Heroku.  
   - Leaked info: request `/status`, `/health`, `/.well-known/`, and inspect JS bundles for hardcoded keys or internal URLs.

3. **Probe the API surface (10 min)**  
   Identify any documented or discovered API base. Check which endpoints return 200 vs 401 without a token, and whether CORS reflects arbitrary origins. Record only what is observable; do not exploit.

4. **Decide**  
   If the 30 minutes produced at least one concrete candidate (dangling CNAME, p=none DMARC, unauthenticated sensitive endpoint, or interesting tech on a high-value host), continue to full recon. Otherwise drop or deprioritize.

## 4. Quality gate (measurable)

- You can list, in writing, the in-scope assets and any explicit prohibitions.  
- At least one of the three cheap-gap checks was performed and the result recorded.  
- You have a binary go/no-go decision with a one-sentence reason.  
- No out-of-scope requests were sent.

## 5. Common pitfalls

- Spending the first 30 minutes on active subdomain enumeration instead of the cheap gaps.  
- Reporting a DMARC `p=none` without confirming the domain actually sends mail.  
- Treating a 404 on a bucket name as a confirmed takeover without ownership evidence and program permission.  
- Expanding scope because an interesting subdomain appeared in certificate transparency.

## 6. Sources

- https://dev.to/kaizhou_sec/i-gave-an-ai-30-days-to-make-real-money-heres-day-1-g4d (30-minute recon checklist, Dec 2026)
- https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/README.md (Phase 0 scope classification)
- https://xhack.io/blog/bug-bounty-methodology (2026 validation-first phases)
