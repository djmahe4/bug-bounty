# Access Control Skill

Operational workflow for testing IDOR / BOLA / broken object-level authorization. Wikilink: [[Access-Control-Playbook]]

## When to use

- After recon has produced authenticated API endpoints or pages that return user-specific data.
- When a program lists “access control”, “IDOR”, “BOLA”, or “broken authorization” as in-scope.
- Before spending more than 20 minutes on a single candidate endpoint.

## Prerequisites

- Two valid authenticated accounts (or program-provided test accounts) in the same tenant.
- Proxy (Burp, Caido, or mitmproxy) with the sessions captured.
- Current program scope document and recent disclosed reports for the target.
- The candidate URL or request from [[Recon-Methodology]] or manual mapping.

## Workflow

1. From the recon notes, list endpoints that accept an object identifier (path, query, or JSON body).
2. With Account A, perform the normal action and save the exact request.
3. Identify the identifier that points to A’s resource.
4. Replace that identifier with one belonging to Account B.
5. Replay the modified request using Account A’s credentials.
6. If the response contains B’s data or the write succeeds, capture the pair and stop.
7. Run the seven-question validation gate from the validation skill.
8. If valid, draft the report using the report-writing skill; otherwise document why it failed and move on.

## Quality gate

- At least one clean cross-account request/response pair saved.
- Identifier change is the only modification.
- Impact statement written in one sentence.
- Scope citation recorded.
- No more than two records accessed for the proof.

## Common pitfalls

- Testing with a single account (cannot prove cross-boundary access).
- Assuming a 403 means the endpoint is safe; try method or parameter variations.
- Reporting theoretical “I could change the ID” without a successful response.
- Expanding the PoC into bulk enumeration.
- Ignoring secondary identifiers in JSON bodies or headers.

## Sources

- https://raw.githubusercontent.com/su6osec/Bug-Bounty-Hunting-Methodology-2026/main/vulnerabilities/idor.md
- https://hackerone.com/reports/3862641
- https://securehyperloop.com/bug-bounty/idor
