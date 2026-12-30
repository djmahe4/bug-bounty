# Origin IP and Cloud Takeover Skill

Operational workflow for discovering origin IPs behind WAFs/CDNs and claimable cloud buckets. Wikilink: [[Recon-Methodology]]

## 1. When to use

- After passive and active subdomain enumeration has produced a list of CNAMEs.
- When a program lists cloud storage or “takeover” as in-scope, or when dangling CNAMEs appear in recon.
- Before spending more than 30 minutes on a single candidate bucket or origin IP.

## 2. Prerequisites

- Current program scope document (explicit permission for takeover testing or origin probing).
- subfinder, dnsx, httpx installed and updated.
- Two test accounts only if the takeover enables further authenticated testing.
- Clean notes from [[Recon-Methodology]] Phase 1–2.

## 3. Workflow (numbered, commands)

1. Generate candidate CNAMEs:
   ```bash
   subfinder -d target.com -silent | dnsx -silent -cname | grep -E "s3.amazonaws|storage.googleapis|blob.core.windows|herokuapp|github.io" > cnames.txt
   ```
2. Probe for 404 / unclaimed signals:
   ```bash
   httpx -l cnames.txt -mc 404 -title -tech-detect -silent -o candidates.txt
   ```
3. For each candidate, manually confirm the bucket or hostname is unclaimed and that the program scope allows claiming it. Do not claim yet.
4. For origin IP: query historical DNS (RapidDNS, SecurityTrails, ViewDNS) for A/AAAA records that pre-date CDN migration. Compare response body or favicon hash against the CDN front.
5. If a strong signal exists and is in scope, document the exact CNAME, the 404 response, and the historical record. Stop. Do not exploit further.
6. Run the seven-question validation gate from the validation skill.

## 4. Quality gate

- At least one concrete artifact (CNAME + HTTP status + historical DNS record or 404 body) is captured.
- Scope permission for the specific action is quoted from the program policy.
- No live claim or data access occurred without explicit program allowance.
- Candidate either passes all seven validation questions or is discarded with a written reason.

## 5. Common pitfalls

- Claiming a bucket that belongs to a third party or is still in use by the program.
- Treating every 404 as a takeover (many are intentional).
- Probing origin IPs that the program explicitly lists as out of scope.
- Automating the claim step.

## 6. Sources

- https://github.com/Cyber-note/Full-Bug-Bounty-Hunting-Methodology-2026
- https://blog.rapiddns.io/posts/find-origin-ip-dns-history/
- https://github.com/su6osec/Bug-Bounty-Hunting-Methodology-2026 (recon checklist patterns)
