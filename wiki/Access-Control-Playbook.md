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


## Identity Matrix and BFLA Testing (additive 2026)

Broken Function Level Authorization (BFLA / API5:2023) remains under-tested relative to horizontal IDOR. Build a small identity matrix before deep testing.

| Perspective | Token | Expected on own object | Expected on foreign object | Expected on admin function |
|-------------|---------|------------------------|----------------------------|----------------------------|
| Anonymous   | none    | 401                    | 401                        | 401                        |
| User A      | A       | 200                    | 403/404                    | 403                        |
| User B      | B       | 200                    | 403/404                    | 403                        |
| Admin       | admin   | 200                    | 200                        | 200                        |

Why it works: vertical role checks and function-level gates are frequently missing on secondary endpoints (export, invite, billing, settings) even when object-level checks exist. When to use: after the basic horizontal IDOR matrix is complete and you have an admin or higher-privilege account (or a role-gated endpoint discovered via JS).

```bash
# Example: replay an admin-only action with a user token
curl -s -X POST "https://app.target.example/api/admin/invite" \
  -H "Authorization: Bearer <USER_A_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"email":"attacker@example.com","role":"admin"}'
```

Related: [[AI-Chatbot-And-LLM-Surface|AI chatbot surface]]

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

## Empirical BOLA Taxonomy from 2021–2026 Disclosures (additive 2026)

An empirical analysis of 107 classified HackerOne disclosures tagged IDOR or Improper Access Control (sampling frame 2021–January 2026) found that 78.5% were confirmed in-scope BOLA. Action-Level Object BOLA (unauthorized state-changing actions on another user’s objects) accounted for 41.7% of confirmed cases and, together with Direct Object Reference BOLA, formed the two dominant families. List/bulk endpoints and secondary identifiers (encoded emails, body UUIDs) appeared frequently.

Why it works: the data show that object-level checks on write/action paths and on list endpoints are the highest-yield gaps still being disclosed. When to use: after the basic two-account horizontal matrix, prioritize action endpoints (invite, export, delete, update) and any list/query that filters by parent but not by viewer.

Sources:
- https://arxiv.org/html/2605.25865v1

Related: [[Validation-Skill|validation]]


## 2026 BOLA Header Bypass and Empirical Taxonomy Follow-up (additive 2026)

An arXiv preprint (2605.25865, May 2026) analyzed 107 classified HackerOne disclosures tagged IDOR or Improper Access Control (2021–2026 sample). 84 (78.5 %) were confirmed in-scope BOLA. Action-Level Object BOLA (unauthorized state-changing actions on another user’s objects) accounted for 41.7 % of confirmed cases and tied Direct Object Reference BOLA as the dominant families.

Concrete 2026 cases continue the pattern:

- CVE-2026-30956 (OneUptime, CVSS 9.9): `is-multi-tenant-query` header bypass plus `projectid` header override allowed cross-tenant data exposure, reset-token leak and account takeover.
- Zitadel Management API issues (CVE-2026-32131 and related): low-privilege tokens could read other tenants’ OIDC configuration.
- GraphQL field-level / nested-object pivots remain high-value; a December 2025 HackerOne report ($12 500) changed `certificationId` in a mutation to delete other users’ records.

Why it works: many APIs still trust client-supplied tenant or object identifiers in headers or GraphQL variables without a server-side ownership check. When to use: after mapping authenticated endpoints that accept an object ID, tenant header, or GraphQL variable; always test with two accounts in the same tenant and one account from a different tenant when the program permits.

Sources:
- https://arxiv.org/html/2605.25865v1
- https://github.com/H-mmer/pentest-agents (hunt-idor skill references)

Related: [[Cloud-IAM-Playbook|cloud IAM]], [[Validation-Skill|validation skill]]



## Unauthenticated IDOR Leading to Account Takeover (additive 2026)

Purpose: Capture cases where an unauthenticated or low-privilege caller can mutate another user’s identity attribute (email, phone, recovery method) and then complete password reset. These still appear in 2026 HackerOne disclosures and map cleanly to BOLA Action-Level.

### Concrete pattern from disclosed reports

1. Registration or profile endpoint returns a numeric or UUID user identifier in the response body.
2. An unauthenticated or session-less request to an update endpoint accepts that identifier plus a new email/phone.
3. Password-reset flow then sends the token to the attacker-controlled address.

Example impact observed: change of account email without authentication, followed by recovery-driven takeover (DoD program, report #685338 class).

### Additional places object references hide (beyond path/query)

- JSON body fields that look like “id”, “user_id”, “account”, “profileId”.
- Header values (X-User-Id, X-Account) that the backend trusts when a valid session cookie is also present.
- GraphQL arguments or mutation inputs.
- Encoded values (base64, JWT sub claim) that decode to a different user’s identifier.
- Secondary endpoints (avatar upload, webhook config, billing) that accept the same identifier.

When to use: After you have two test accounts and have confirmed the program allows testing of account-update and recovery flows. Stop at the minimal proof that Account A’s session (or no session) changed Account B’s email.

Sources:
- Public HackerOne disclosures of unauthenticated profile-update IDOR leading to recovery ATO (class observed in 2026 DoD-related reports)
- https://dev.to/sekhonetz/testing-rest-api-authorization-flaws-a-practical-guide-to-catching-idorbola-40fh (practical IDOR/BOLA locations)

## Two-Account Method Refinement for IDOR/BOLA (additive 2026-12-31)

Recent guides emphasize the two-account method as the reliable way to find object-level authorization gaps in 2026 APIs and SPAs. Map every object reference (path, query, body, header, GraphQL arg), then replay each from a second account of the same role. Cover every HTTP verb and secondary endpoints (export, download, print, invite).

Concrete checklist:

1. Two accounts of identical role (A and B); optionally one higher-privilege if available.
2. Capture every request that returns or mutates an object belonging to A.
3. Substitute B’s identifiers and replay with A’s credentials.
4. Confirm the response contains B’s data or accepts the mutation.
5. Stop at minimal proof; never bulk-collect.

Why it works: servers that trust client-supplied identifiers without an ownership check fail this test consistently. When to use: after mapping the authenticated surface of any multi-user API or SPA; export/download endpoints are frequently overlooked.

Sources:
- https://appsec-labs.com/how-to-test-for-idor/
- https://securehyperloop.com/bug-bounty/idor

Related: [[Validation-Skill|validation]]

<!-- backlinks:auto-start -->

## Backlinks

- [[ai-agentic-workflows\|AI Agentic Workflows]]
- [[ai-chatbot-and-llm-surface\|AI Chatbot and LLM Attack Surface]]
- [[cloud-iam-playbook\|Cloud IAM Playbook]]
- [[learning-path\|Learning Path]]
- [[nuclei-templates\|Nuclei Templates]]
- [[recon-methodology\|Recon Methodology]]
- [[validation-skill\|Validation Skill]]

<!-- backlinks:auto-end -->
