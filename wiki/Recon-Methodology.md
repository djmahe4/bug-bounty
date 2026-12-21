---
title: Recon Methodology
category: recon
tags:
- recon
- subfinder
- httpx
- katana
- dnsx
order: 20
aliases:
- recon
---

# Recon Methodology (2026)

Phase-by-phase pipeline from passive subdomain discovery to JavaScript analysis. Commands are the common ProjectDiscovery forms; adjust rate limits and sources to match program rules. See [[Dorking-Arsenal]] for complementary OSINT operators and [[Tooling-2026]] for install lines.

## Phase 1 — Passive subdomain enumeration

Zero interaction with the target infrastructure.

```bash
subfinder -d example.com -all -recursive -silent -o subs_subfinder.txt
echo example.com | assetfinder --subs-only > subs_assetfinder.txt
# Certificate transparency (one-liner; respect rate limits)
curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | sort -u > subs_crt.txt
```

Merge and deduplicate:

```bash
cat subs_*.txt | tr '[:upper:]' '[:lower:]' | sort -u > all_subs.txt
```

## Phase 2 — Active probing and resolution

```bash
# DNS resolution with wildcard filtering
dnsx -l all_subs.txt -silent -resp -o resolved.txt

# Live HTTP probing with tech and title
cat resolved.txt | awk '{print $1}' | httpx -silent -title -tech-detect -status-code -content-length -o httpx.txt

# Optional port scan on high-value hosts only (scope-checked)
# naabu -l high_value.txt -top-ports 100 -silent | httpx -silent -o ports_httpx.txt
```

## Phase 3 — Infrastructure mapping

```bash
# ASN / CIDR (example with asnmap if available)
# asnmap -d example.com -silent

# PTR reverse on a known CIDR (only if in scope)
# echo 203.0.113.0/24 | dnsx -silent -resp-only -ptr > ptrs.txt
```

Document ownership evidence before expanding beyond the program’s listed assets.

## Phase 4 — JavaScript and endpoint analysis

```bash
# Crawl with JS extraction
katana -u https://example.com -jc -silent -d 2 -o katana.txt

# Extract endpoints from collected JS
cat katana.txt | grep -E '\.js$' | httpx -silent -o js_live.txt
# Then manually or with tools review for API routes, keys, and internal hosts
```

## When to stop

Stop a recon phase when any of the following is true:

- New unique live hosts or endpoints per additional 15 minutes drop below 2.
- You have covered the program’s listed assets plus obvious certificate and GitHub signals.
- Rate-limit or scope warnings appear.
- You have a short prioritized list (live hosts + interesting endpoints) ready for manual review or template scanning.

Further expansion usually yields duplicates or out-of-scope assets. Move to validation or targeted dorking ([[Dorking-Arsenal]]) instead of endless enumeration.

Related pages: [[Dorking-Arsenal]], [[Tooling-2026]]



## Phase 5 — WAF Bypass and Origin IP Discovery (additive 2026)

From public methodologies: favicon hash, historical DNS, analytics IDs can reveal origin servers behind CDNs.

```bash
# Example: favicon hash lookup (tools vary; confirm in scope)
# favUp or manual: extract favicon, hash, search Shodan http.favicon.hash:<hash>
```

Always document evidence of ownership and stay within program rules. See [[Dorking-Arsenal]] for complementary searches.

## Phase 6 — Virtual Host Enumeration

Some services respond only to correct Host headers.

```bash
# On a known IP (scope-checked)
# ffuf -u http://IP -w wordlist -H "Host: FUZZ.example.com" -mc 200,301,302,403
```

Stop when diminishing returns or scope boundaries are reached.

## Phase 0 — Scope Classification (additive 2026)

Classify the target before any tool runs (wide / medium / narrow) using the program’s listed assets, certificate transparency signals, and GitHub organization. Document the classification and the high-value surfaces (admin, API, staging, cloud metadata paths).

Why it works: prevents wasted enumeration on out-of-scope assets and focuses the later phases. When to use: at the start of every engagement, especially when the program lists only a few domains.

Source: https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/README.md

Related: [[Cloud-IAM-Playbook|cloud playbook]], [[MCP-Security|MCP security]], [[Access-Control-Playbook|access control]]

## Related

- Origin IP and cloud takeover skill (`skills/origin-ip-takeover-skill.md`) — operational workflow for the pipeline above.
- [[Bugbounty-Fyi-MCP|bugbounty.fyi program lookup]]


- [[Agentic-Scope-Enforcement|agentic scope enforcement skill]] — deterministic gates for agentic recon

- [[AI-Chatbot-And-LLM-Surface|AI chatbot surface]]
- [[AI-Agent-Exposure-Playbook|AI agent exposure]]
- [[Agentic-Threat-Landscape-2026|agentic threat landscape]]

## AI Agent and MCP Discovery Signals (additive 2026)

After standard live-host probing, filter for agent-related hostnames and cross-check certificate transparency. See [[AI-Agent-Exposure-Playbook|AI agent exposure playbook]] for the full checklist.

```bash
grep -iE 'agent|copilot|mcp|assistant|ai-' httpx.txt > agent_candidates.txt
```

Why it works: many exposed agents appear as ordinary subdomains or iframe embeds; the filter surfaces them for manual scope review. When to use: on programs that include AI features.

Sources:
- https://blog.lufsec.com/avishai-efrat-zenity-exposed-ai-agents/



## Origin IP Discovery and S3 Takeover Pipeline (additive 2026)

Purpose: Surface origin IPs behind WAFs/CDNs and claimable cloud buckets that still appear in 2025–2026 disclosures. Use only after passive recon has produced candidate CNAMEs; treat every claim as a potential takeover that must be verified in-scope.

### S3 / cloud bucket takeover one-liner (from Cyber-note methodology)

```bash
subfinder -d target.com -silent \
| dnsx -silent -cname \
| grep -E "s3.amazonaws|storage.googleapis|blob.core.windows" \
| httpx -mc 404 -silent \
| while read -r sub; do
    # Claim only if program scope explicitly allows and bucket name is free
    echo "CANDIDATE: $sub"
  done
```

Why it works: Many programs still leave dangling CNAMEs pointing at unclaimed S3/GCS/Azure blobs. A 404 on the bucket name is a strong signal. When to use: After Phase 1–2 passive/active subdomain enum, before deep exploitation. Always confirm the program allows takeover testing and that the bucket is not a production asset of a third party.

### Origin IP signals

- Historical DNS (RapidDNS, SecurityTrails, ViewDNS) for A/AAAA records that pre-date CDN migration.
- Certificate transparency for certs issued to the origin hostname.
- Favicon hash or unique response body that matches the CDN front but resolves differently on direct IP.

Pitfall: Hitting an origin IP can bypass rate limits or WAF rules and may be out of scope if the program lists “CDN only.” Stop at discovery; do not exploit further without explicit permission.

Sources:
- https://github.com/Cyber-note/Full-Bug-Bounty-Hunting-Methodology-2026 (raw README fetched Dec 2026)
- https://blog.rapiddns.io/posts/find-origin-ip-dns-history/ (RapidDNS origin IP walkthrough)


## 30-Minute Target Filter (additive 2026)

Purpose: Rapid go/no-go filter before full enumeration. Surface high-hit-rate, low-skill gaps that many hunters skip.

Workflow (≈30 min):
1. Read scope and rules (5 min) — note suspensions, mobile-only, or rate limits.
2. Cheap gaps (10 min):
   - DMARC/SPF: `dig +short TXT _dmarc.example.com` — `p=none` on a sending domain is often reportable.
   - Dangling CNAMEs to unclaimed S3/GCS/Azure/Heroku.
   - Version or health endpoints (`/status`, `/health`, `/.well-known/`) and JS bundles with keys or internal hosts.
3. Light API probe (10 min) — which endpoints return 200 without a token; CORS reflection.
4. Decide: continue only if at least one concrete candidate appeared.

Why it works: the first 30 minutes filter targets that will not pay; the gaps are usually in DNS, forgotten endpoints, or shallow auth checks. When to use: at the start of every engagement, before Phase 1 subdomain enum or any agentic pipeline.

Sources:
- https://dev.to/kaizhou_sec/i-gave-an-ai-30-days-to-make-real-money-heres-day-1-g4d
- https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/README.md

Related: [target triage skill](../skills/target-triage-skill.md)

<!-- backlinks:auto-start -->

## Backlinks

- [[access-control-playbook\|Access Control Playbook]]
- [[agentic-scope-enforcement\|Agentic Scope Enforcement]]
- [[agentic-threat-landscape-2026\|Agentic Threat Landscape 2026]]
- [[ai-agent-exposure-playbook\|AI Agent Exposure Playbook]]
- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[ai-chatbot-and-llm-surface\|AI Chatbot and LLM Attack Surface]]
- [[bugbounty-fyi-mcp\|Bugbounty.fyi MCP]]
- [[cloud-iam-playbook\|Cloud IAM Playbook]]
- [[dorking-arsenal\|Dorking Arsenal]]
- [[home\|Home]]
- [[learning-path\|Learning Path]]
- [[nuclei-templates\|Nuclei Templates]]
- [[tooling-2026\|Tooling 2026]]
- [[validation-skill\|Validation Skill]]

<!-- backlinks:auto-end -->
