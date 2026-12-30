# Agentic Scope Enforcement Skill

Operational workflow for preventing out-of-scope requests when using AI agents or MCP tools during bug-bounty work. Wikilink: [[AI-Agentic-Workflows]]

## 1. When to use

- Starting any agentic recon or testing session that can issue HTTP requests, tool calls, or shell commands against live targets.
- When an AI coding assistant (Claude Code, Cursor, etc.) is connected to recon or exploitation tools.
- Before enabling MCP servers that have network or filesystem capabilities.

## 2. Prerequisites

- Current program scope document (domains, APIs, out-of-scope list).
- huntleash (or equivalent deterministic scope gate) installed and configured against the program platforms.
- Clean browser profile or fresh session for later manual verification.
- Familiarity with [[Recon-Methodology]] and the seven-question validation gate.

## 3. Workflow (numbered, commands)

1. Export or download the current program scope into a local file (JSON or text list of in-scope hosts).
2. Configure the scope gate:
   ```bash
   # Example with huntleash (adjust for your install)
   huntleash --program "target-program" --platforms hackerone,bugcrowd --output scope.json
   ```
3. Install the Claude Code / MCP hook or proxy so every outbound request is checked against the scope file before it leaves the machine.
4. Start the agent session with a narrow prompt that references the scope file and forbids any target not listed.
5. After the agent produces candidates, manually re-run the highest-signal requests from a clean session.
6. Pass every candidate through the seven-question validation gate before drafting a report.

## 4. Quality gate

- Zero requests observed to out-of-scope hosts during the agent session (proxy or hook logs confirm).
- Every reported finding was reproduced manually from a clean session.
- Scope file timestamp is less than 24 hours old.

## 5. Common pitfalls

- Relying on the model’s interpretation of the policy text instead of a deterministic allow-list.
- Forgetting that third-party CNAMEs, hex IPs, or userinfo tricks can bypass naïve filters.
- Leaving the scope gate disabled after a “quick test.”
- Submitting agent-generated steps without manual reproduction (platforms penalize unverified AI reports).

## 6. Sources

- https://github.com/zwanski2019/huntleash
- https://github.com/zwanski2019/forkgap
- https://github.com/zwanski2019/patchsiblings
- 
- https://xhack.io/blog/ai-bug-bounty-policy
