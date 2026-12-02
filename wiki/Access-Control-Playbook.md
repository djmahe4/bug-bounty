---
title: Access Control Playbook
category: exploitation
tags:
- idor
- bola
- access-control
- api
- owasp
order: 32
---

# Access Control Playbook

Purpose: Systematic testing for Insecure Direct Object References (IDOR), Broken Object Level Authorization (BOLA), and related access-control flaws that continue to pay out on HackerOne and Bugcrowd in 2025–2026. Focus on horizontal and vertical privilege boundaries in APIs, mobile backends, and multi-tenant SaaS.

## Workflow

### Identify candidate endpoints

```bash
# From recon output: look for numeric/UUID parameters, user/resource IDs
cat all_urls.txt | grep -E '(id|user|account|order|report|comment)=[0-9a-fA-F-]{4,}' | sort -u > idor_candidates.txt

# GraphQL or REST collections from JS analysis
# Manual: capture authenticated requests that return user-specific data
```

### Test matrix (own two accounts)

1. Create Account A and Account B (or use program-provided test accounts).
2. With Account A, capture a request that reads or writes a resource belonging to A (e.g., `/api/v1/users/123/profile`, `/reports/456/reference.json`).
3. Replace the identifier with one belonging to Account B.
4. Replay with Account A’s session cookies/tokens.
5. Observe whether the response contains B’s data or accepts the write.

### Common patterns that still work (2026 disclosed reports)

| Pattern | Example signal | Why it works | When to use |
|---------|----------------|--------------|-------------|
| Direct ID swap in path or query | `/users/{{id}}/notes` | Server trusts client-supplied ID without ownership check | After mapping authenticated API surface |
| Error-body leakage | POST `/reports/{{id}}/reference.json` with empty body returns private fields in error | Error handlers serialize the object before authz | On endpoints that return structured errors |
| Bulk or list endpoints | `/comments?post_id=other` returns private comments | List queries filter by parent but not by viewer | Shared resources (posts, tickets, campaigns) |
| Method or content-type swap | GET protected, PUT succeeds | Authz applied only to specific verbs | After a blocked GET |
| Encoded or secondary identifiers | Base64 email, secondary UUID in JSON body | Different ID format bypasses the primary check | When primary ID is checked but body has another |

### Minimal proof checklist

- [ ] Two distinct authenticated sessions
- [ ] Exact request/response pair showing cross-account data
- [ ] Impact sentence: “Account A can read/write Account B’s private notes/report/comments”
- [ ] No bulk scraping; stop at one or two records
- [ ] Confirm the endpoint is in scope and not a known duplicate

## Pitfalls

- Changing an ID that the server ignores (returns your own data anyway) is not an IDOR.
- Many 2026 programs require severity scoring; map the finding to the program’s table before reporting.
- Mobile and API-only surfaces often hide the same flaws behind non-browser clients; replay in Burp or curl.
- Vertical privilege (user → admin) is rarer but higher impact; test role-gated endpoints the same way.
- Over-collection of data turns a valid report into a policy violation.

## Sources

- https://hackerone.com/reports/4191937 (Essity private post comments IDOR, 2026-11)
- https://hackerone.com/reports/3862641 (HackerOne report details via reference.json, $15k)
- https://securehyperloop.com/bug-bounty/idor (aggregated 2024–2026 IDOR write-ups)
- https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/vulnerabilities/idor.md

Related: [[Recon-Methodology|recon pipeline]], [[Nuclei-Templates|nuclei]], [[Validation-Skill|validation]], [[Cloud-IAM-Playbook|cloud IAM]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[cloud-iam-playbook\|Cloud IAM Playbook]]
- [[learning-path\|Learning Path]]
- [[nuclei-templates\|Nuclei Templates]]
- [[recon-methodology\|Recon Methodology]]
- [[validation-skill\|Validation Skill]]

<!-- backlinks:auto-end -->
