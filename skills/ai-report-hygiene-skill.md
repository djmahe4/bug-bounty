# AI Report Hygiene Skill

## 1. When to use
Use before submitting any report where an LLM assisted recon, payload generation, description drafting, or severity suggestion. Also use when a platform policy mentions AI, verification, or autonomous tools.

## 2. Prerequisites
- Working PoC that you personally reproduced.
- Program policy page open (HackerOne Code of Conduct, Bugcrowd March 2026 post, Intigriti Community CoC).
- Clean session and two test accounts when impact involves access control.

## 3. Workflow (numbered, commands)
1. Reproduce the finding from a clean state; capture request/response that proves the issue.
2. Strip any text the model invented (non-existent endpoints, placeholder parameters, unobserved impact).
3. Confirm severity matches observed impact; do not accept model-rounded-up scores.
4. Add disclosure block if required:
   ```
   AI assistance: Used [tool] to [purpose].
   Verification: Reproduced myself on [date] against [target] using accounts A and B.
   Verified by: [handle]
   ```
5. Run the eight-point checklist from Platform-Rules-2026 before submit.

## 4. Quality gate (measurable)
- Report contains only observed facts and a working, copy-pasteable PoC.
- Severity field matches demonstrated impact (required on many programs after 21 Sep 2026).
- No consecutive invalid pattern that would trigger Bugcrowd review (10 consecutive).

## 5. Common pitfalls
- Submitting model-written steps you never executed.
- Inflated severity that programs treat as a conduct violation.
- Forgetting to disclose when the program (Intigriti, Django) requires it.
- Letting an agent submit without human validation (HackerOne forbids full autonomy).

## 6. Sources
- https://xhack.io/blog/ai-bug-bounty-policy
- https://xhack.io/blog/bug-bounty-methodology
- https://redrouter.org/blog/hackerone-bugcrowd-ai-workflow
