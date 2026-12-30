# Platform Rules Skill

Operational checklist for 2026 platform severity and AI-report rules. Wikilink: [[Platform-Rules-2026]]

## When to use

- Before submitting any report to HackerOne, Bugcrowd, or similar platforms.
- When an AI or agent has drafted impact text or steps.
- When a program lists severity as required.

## Prerequisites

- Confirmed finding that passed the seven-question validation gate.
- Program policy open (scope, severity method, AI disclosure rules).
- Clean test accounts only.

## Workflow

1. Confirm the finding is reproducible from a clean session.
2. Open the program’s severity guidance and select the matching CVSS version or VRT rating.
3. Write the impact as one concrete sentence describing what an attacker gains.
4. If AI assisted any step, note it only if the program requires disclosure.
5. Redact all tokens and PII from evidence.
6. Run the platform’s required fields checklist.
7. Submit and record the report ID.

## Quality gate

- Severity field is filled when required.
- Impact sentence matches observed behavior, not a generic label.
- No unverified AI-generated steps remain.
- All evidence is redacted.
- Asset and bug class are explicitly in scope.

## Common pitfalls

- Leaving severity blank on programs that require it after 21 September 2026.
- Submitting AI-drafted reports without personal reproduction.
- Inflating severity beyond demonstrated impact.
- Including out-of-scope assets discovered during recon.

## Sources

- https://xhack.io/blog/bug-bounty-methodology
- https://xhack.io/blog/bug-bounty-platforms-compared
